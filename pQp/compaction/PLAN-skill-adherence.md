# Plan: Skill-Adherence nach Compaction (Teilplan Skills)

Stand 2026-12-24 · Eigener Plan nur für dieses Paket, sauber getrennt vom
Schwellen-Plan (`PLAN-compaction-thresholds.md`); Gesamtübersicht: `PLAN.md`.
Abgeleitet aus `pQp/skill-adherence/PLAN.md` (Vorläufer @ `84968efb94`) und dem, was
tatsächlich gebaut und abgenommen wurde. Details: `PAPER-skill-adherence.md`,
`DEVELOPER.md`; Belege: [2026-12-24-compaction-abschluss.md](https://github.com/peterQpan/opencode/blob/6a8c4767087c7488d1ccf6bfe328b194b643cc8a/pQp/local-ceck-run/2026-12-24-compaction-abschluss.md) (K01–K06, K08, Zusatz, §4).
Dieses Paket **baut auf** dem Schwellen-Paket auf: `E` kommt von dort, hier wird nur
entschieden, **was** nach der Compaction erhalten bleibt.

## Ziel

Ausgewählte geladene Skills bleiben nach Summary-Compaction vollständig und unverändert
als harte Instruktion im Kontext — Volltext unter festem Wrapper, ohne Setup-Neustart,
ohne Re-Injektions-Schleife. Modus, Auswahl, Warnleiter und Agent-Scope sind über
`compaction.skills` konfigurierbar. Default `off` = Verhalten wie upstream.

## Was wir gemacht haben (Reihenfolge)

1. **Basis/Integration**: Gepinntes S `3e33ade3d5` als `2cadd73998` auf den
   Schwellen-Stand cherry-gepickt. Die 2 erwarteten additiven Konflikte
   (`packages/schema/src/config/compaction.ts`, `packages/core/src/config/normalize.ts`)
   durch Behalten beider Blöcke gelöst — Schwellen- und Skills-Felder koexistieren.
2. **Vertrag (`skill-adherence.ts`)**: `decode`, `validateInclude`, `agentEnabled`,
   `omitListB`, `WRAPPER`/`wrap`, `candidates`, `measure`, `notice`, `haltOutcome`,
   `injectionKey`; Contract-Tests S01–S16.
3. **Schema + Config**: `SkillSettings` in `packages/schema/src/config/compaction.ts`,
   Validierung in `normalize.ts`, Live-Observer in `observers.ts`.
4. **Service (`skill-adherence-service.ts`)**: Hook nach `Compaction.Ended`, durable
   Synthetic-Injektion, `exclude`/`include`-Kontrollen, Epoch-Idempotenz über
   `compactionSeq`, Halt mit `question`-Permission-Check, Native-Hinweis.
5. **Historie**: `recent-text.ts` (Liste-B-Unterdrückung in `big`), `context.ts`,
   `history.ts`, `runner/to-llm-message.ts` für die Synthetic-Grenze.
6. **Korrekturen der Abschlussprüfung** (jeweils kleinster reproduzierender Test zuerst,
   rot → grün):
   - **K01 `bcd51ba809`**: Am produktiven `afterCompaction`-Aufruf `triggerCeiling(...)`
     (`E`) statt `calculateCeiling(...)` (`B`) übergeben — exakt der Referenz-Commit.
   - **K02 `8c0f6f9e96`**: Property-Generator in `normalization.test.ts` erzeugt jetzt nur
     semantisch gültige Skill-Settings (geordnetes, distinktes 1–100-Warn-Triple;
     `custom` immer mit nicht-leerem `include`). Produktvalidierung unberührt.
     Seed 22 vorher rot (`warn 46/1/6`), nachher grün; 5 Vollläufe 54/54.
   - **K03 `66c67d92ce`**: Caller schließt Native-Ergebnisse nicht mehr aus; der Service
     publiziert genau einen sachlichen provider-managed Hinweis (kein Ceiling-STOP, kein
     `question`, keine Re-Injektion). Epoch-Idempotenz deckt auch notice-only Epochen.
   - **K04 `38932f3a21`**: Schreibweg existierte nicht (nur Leser) → bestehendes
     permission-geprüftes `skill`-Tool um optionales `action: "exclude" | "include"`
     erweitert. Publiziert durable `SessionEvent.Synthetic`-Kontrolle nur für die
     aufrufende Session + aufgelöste bekannte Skill-ID. Kein neues Tool, kein
     Chattext-Parsing, kein SQL.
   - **K05/K06 `f644f6d924`**: Custom-Warn-Grenztest {20,40,60} ergänzt (S06-Grenzen
     9/10/11/24/25/49/50 unverändert korrekt). K06: Der gemeinsame `notice()`-Stopptext
     fordert kein `question` mehr; der Service hängt die `multiple: true`-Anweisung nur
     im erlaubten Zweig an, sonst expliziten fail-closed-Hinweis. Wrapper-Multiline-Test
     (Trim nur außen) ergänzt.
   - **Typecheck-Fixes `4557c43e9c`** (nur Tests, keine Assertions): schemalose
     `encoded`-Verengung, Field-Union-Verengung, ungenutzter Import.
7. **Stack-Rebuild**: Nach dem Test-Fix des Schwellen-Pakets (`90735f9b7f`) wurde dieser
   Branch linear darauf neu aufgebaut (gleiche Bäume, neu cherry-gepickt), sodass
   `merge-base --is-ancestor $T_FINAL HEAD` gilt. Die Pre-Rebuild-Hashes sind verworfen.

## Abnahmekriterien und Ergebnis

- `off` lässt Baseline unverändert; `big` = alle geladenen Skills (inkl. später
  geladener), `custom` = exakt `include` in konfigurierter Reihenfolge.
- Volltext + konstanter Wrapper, genau einmal pro Epoche/Skill, keine Kürzung;
  Multiline-Text wird nur außen getrimmt, Einrückung innen bleibt.
- Eine Warnleiter (10/25/50 %, streng `>`, keine Rundung vor dem Vergleich) auf
  `total = baseTokens + skillTokens` (inkl. Wrapper-Token, ein Nenner für alle Stufen),
  unabhängig davon `total >= E` als zweiter Stopp. Im Stopp wird nichts injiziert.
- Halt: sichtbarer Hinweis mit Namen, Token, Anteil und `E`. Erlaubt: Anweisung, mit
  `question` (`multiple: true`) zu wählen, Auswahl danach per K04-Eingang eintragen.
  Verweigert: explizit fail-closed, keine Dialogaufforderung irgendwo (assertiert).
- Native Compaction: genau ein Hinweis, keine Re-Injektion; fehlgeschlagene Native-
  Compaction publiziert nichts; `off`/Nicht-Opt-in-Subagent publiziert nichts (K03).
- Chat-Steuerung: Sequence laden → `exclude` → Compaction (nur übrige) → `include` →
  Compaction (beide je einmal) produktiv verifiziert; unbekannte ID abgelehnt;
  Kontrollen durable in der DB, nie im modell-sichtbaren Verlauf (K04). Subagents aus
  ohne explizites `agents`-Opt-in; Child/Fork erben nichts (S13/S16).
- `big` ohne doppelte Liste B (`omitListB`); Liste A und normale User-Nachrichten
  unberührt. Gleiche `compactionSeq` zweimal + neue Epoche: keine Duplikate (S12).
- Keine neue Tabelle/Migration/Event-Type; unbekannte `include`-IDs sichtbarer
  Config-Fehler mit Pfad `compaction.skills.custom.include` (C3), keine zweite Registry.
- **K08 BASELINE (fremd):** `test/plugin/supervisor.test.ts` isoliert 9 pass / 2 fail
  identisch auf U und diesem Stand (zweimal) — kein Teil dieses Pakets, keine Reparatur
  in diesem Auftrag. Im Full-Core-Lauf ein dritter Supervisor-Timeout nur unter Last
  (isoliert grün beidseitig): als lastabhängig berichtet, nicht als Regression und nicht
  als bewiesene Baseline gezählt.
- Deterministisch (kombiniert): fokussiert 168 Tests grün (9 Dateien inkl. Integration);
  `bun run check` 35/35; Site-Checks exit 0. Full-Core: 9037 pass / 341 skip / 3 fail /
  1 error — nur Supervisor-Familie bzw. bewusstes Rollback-Fixture; **nicht fehlerfrei**.

## Provenienz

| Item | Wert |
|---|---|
| Vorläufer-Plan | `pQp/skill-adherence/PLAN.md` (Stand `publish/skill-adherence` @ `84968efb94`, gestackt auf Schwellen) |
| Gepinntes S | `3e33ade3d5504ce8d007ad95b431ca22dfc0fc53` |
| Final | Branch `compaction-skills` @ `4557c43e9c5e64c89f8c9d4ed9115547afb2c0eb`, Schwellen-Final `90735f9b7f` ist Ancestor |
| Commits | `2cadd73998` (S) → `bcd51ba809` K01 → `8c0f6f9e96` K02 → `66c67d92ce` K03 → `38932f3a21` K04 → `f644f6d924` K05/K06 → `4557c43e9c` Typecheck |
| Diff | `T_FINAL..HEAD`: 17 Pfade Skills-Integration, keine `pQp/`-Dateien |

## Bewusste Grenzen

- Native Compaction gehört dem Provider: nur Hinweis, keine Re-Injektion.
- Der Service rechnet, der Agent wählt: `question`-Auswertung nicht im Service;
  keine Behauptung über Verhalten beliebiger Modelle; `ask`-Semantik nie aufgeweitet.
- Kein Live-TUI-/Nightrun-Nachweis; alle Belege deterministisch und lokal.
  Abnahme gilt für U zum Fetch-Zeitpunkt; vor Einreichung auf aktuellem `dev` neu prüfen.
