# Plan (konsolidiert): Compaction-Schwellen + Skill-Adherence

Stand 2026-12-24 · Konsolidiert aus `pQp/compaction-thresholds/PLAN.md`,
`pQp/skill-adherence/PLAN.md` und [MAINTAINER-ABSCHLUSSPLAN.md](https://github.com/peterQpan/opencode/blob/6a8c4767087c7488d1ccf6bfe328b194b643cc8a/pQp/local-ceck-run/MAINTAINER-ABSCHLUSSPLAN.md) (dieses Verzeichnis).
Abnahme und Belege: [2026-12-24-compaction-abschluss.md](https://github.com/peterQpan/opencode/blob/6a8c4767087c7488d1ccf6bfe328b194b643cc8a/pQp/local-ceck-run/2026-12-24-compaction-abschluss.md). Begründung: `PAPER-*.md`.
Bedienung: `README.md`, `INSTRUCTIONS.md`. Review: `DEVELOPER.md`.
Sauber getrennte Teilpläne je Entwicklung: `PLAN-compaction-thresholds.md`
(nur Schwellen) und `PLAN-skill-adherence.md` (nur Skills, auf Schwellen gestackt) —
dieser Gesamtplan bleibt die übergreifende Sicht.

## Ziel

Zwei aufeinander aufbauende, lokale Core-Erweiterungen, ohne am Bestand zu rütteln:

1. **Wann** kompaktiert wird (`compaction-thresholds`): optionale Auslöseschwelle
   `E = min(B, T)` unterhalb der bestehenden Buffer-Grenze `B`, über Kontextklassen
   global sowie absolute Token-/Prozentwerte pro Provider und Modell.
2. **Was erhalten bleibt** (`skill-adherence`): ausgewählte geladene Skills überleben
   die Summary-Compaction als harte Instruktion — Volltext, fester Wrapper, ohne
   Setup-Neustart, mit zwei Schleifenschutz-Grenzen (`total >= E` und die
   10/25/50-Warnleiter auf einem gemeinsamen Nenner).

`B` bleibt die unveränderliche Overflow-Grenze. Native Compaction, `keep`,
`summarize` und die `context-usage`-Anzeige bleiben unverändert.

## Reihenfolge (Umsetzung)

1. **Schwellen-Schema (`packages/schema`)**: `Threshold` + `compaction.thresholds`;
   `compactionThreshold` (`PositiveInt`) und `compactionThresholdPercent` (`Percent`)
   in `Provider.Settings`; beide in `Model.Settings` aufnehmen.
2. **Schwellen-Auflösung (`packages/core`)**: `DEFAULT_THRESHOLDS`, `triggerCeiling`,
   `thresholdTokens`, `shareTokens` in `session/compaction.ts`; Werte auf
   `model-resolver.ts:Resolved` tragen.
3. **Schwellen-Konfigurationsfluss**: `config/normalize.ts` dekodiert `thresholds`
   (ganzes Feld bei Fehler verwerfen); `config/plugin/observers.ts` reicht sie an den
   Compaction-Service weiter.
4. **Schwellen-Anschluss**: `due()` und Hintergrund-Vorbereitung auf `triggerCeiling`
   umstellen; `selectModel`-Budget bei `B` belassen.
5. **Skills-Vertrag (`skill-adherence.ts`)**: `decode`, `validateInclude`,
   `agentEnabled`, `omitListB`, `WRAPPER`/`wrap`, `candidates`, `measure`, `notice`,
   `haltOutcome`, `injectionKey`; Contract-Tests S01–S16.
6. **Skills-Schema + Config**: `SkillSettings` in
   `packages/schema/src/config/compaction.ts`, Validierung in `normalize.ts`,
   Live-Observer in `observers.ts`.
7. **Skills-Service (`skill-adherence-service.ts`)**: Hook nach `Compaction.Ended`,
   durable Synthetic-Injektion, `exclude`/`include`-Kontrollen, Epoch-Idempotenz über
   `compactionSeq`, Halt mit `question`-Permission-Check, Native-Hinweis.
   Zentrale Integration: der Service erhält `E` aus `triggerCeiling` (nicht `B`) —
   das war Korrektur K01 der Abschlussprüfung.
8. **Skills-Historie**: `recent-text.ts` (Liste-B-Unterdrückung in `big`), `context.ts`,
   `history.ts`, `runner/to-llm-message.ts` für die Synthetic-Grenze.
9. **Chat-Steuerung**: Schreibweg für `exclude`/`include` über das bestehende,
   permission-geprüfte `skill`-Tool (`action`), durable `SessionEvent.Synthetic`,
   nur aktive Session + bekannte Skill-ID (Korrektur K04).
10. **Doku**: `services/site/src/docs/content/compaction.mdx` ohne neue Überschriften
    ergänzen (17 Übersetzungen bleiben strukturgültig).

## Abnahmekriterien (finaler Stand)

- Schwellen: `E = min(B, T)` in beiden Pfaden (`due` und Hintergrund-Vorbereitung);
  unbekanntes Fenster → `E = B`; Priorität absoluter Wert > Modell-Prozent > Klasse >
  Buffer; Modell > Provider; kleinste deckende Klasse gewinnt; `thresholds: []` =
  exakt altes Verhalten (Matrix K09, alle 6 Zeilen exakt).
- Wiederholte Auto-Compaction: Der historische Fall (Schwelle unter
  Systemprompt + `keep`) wiederholt sich auf U und Schwellen-Stand identisch —
  physikalische Untergrenze, kein Schwellen-Defekt. Keine neue Heuristik, keine
  Schleifenfreiheits-Behauptung (K07, eingegrenzt).
- Skills: `off` unverändert; `big` = alle geladenen Skills, `custom` = exakt die
  `include`-Liste in konfigurierter Reihenfolge; unbekannte IDs sind sichtbarer
  Config-Fehler mit Pfad `compaction.skills.custom.include`; Volltext + konstanter
  Wrapper, genau einmal pro Epoche, keine Kürzung.
- Schutz: eine Warnleiter (10/25/50 %) auf `total = baseTokens + skillTokens`,
  unabhängig davon `total >= E` als Stopp; im Stopp wird nichts injiziert.
- Halt: sichtbarer Hinweis mit Namen, Token, Anteil und `E`; `question`
  (`multiple: true`) nur, wenn erlaubt — sonst fail-closed ohne Dialogversuch (K06).
- Native Compaction: keine Re-Injektion, genau ein sachlicher provider-managed
  Hinweis, epoch-idempotent (K03).
- Sitzungs-Steuerung: `exclude`/`include` durable, letzte Kontrolle pro Skill gewinnt,
  nicht in Child/Fork-Sessions vererbt, nie im modell-sichtbaren Chatverlauf (K04).
- Subagents aus, außer explizitem Opt-in per Agent-ID; keine neue Tabelle, Migration
  oder Event-Type; keine neuen Felder im Provider-Request (`nativeSettings`).
- Deterministisch: `bun run check` 35/35 auf beiden Ständen; fokussierte Suiten
  Schwellen 132 Tests, kombiniert 168 Tests; Site Typecheck/Translations/Build exit 0.
  Full-Core-Lauf ist **nicht** fehlerfrei zu nennen: zwei Supervisor-Tests sind
  belegte BASELINE (identisch auf U), ein dritter ist ein Last-Timeout derselben
  Familie (isoliert grün auf beiden Seiten) — siehe Abschlussbericht §4/K08.

## Provenienz

| Item | Wert |
|---|---|
| U (Basis) | `8d3fd1b49fa0bb8104e7e36d9cb8fdb79dac12dc` (= `upstream/dev` zum Fetch-Zeitpunkt) |
| Schwellen final | Branch `compaction-thresholds` @ `90735f9b7f` (= gepinntes T `1ca4558371` + 1 Test-Commit: stale `ConfigObservers`-Erwartung, `thresholds: []` je Reload-Dokument) |
| Skills final | Branch `compaction-skills` @ `4557c43e9c`, Schwellen-Final ist Ancestor |
| Gepinntes S | `3e33ade3d5504ce8d007ad95b431ca22dfc0fc53` (als `2cadd73998` cherry-gepickt; 2 additive Konflikte in `schema/config/compaction.ts` + `core/config/normalize.ts` durch Behalten beider Blöcke gelöst) |
| Skills-Korrekturen | `bcd51ba809` K01, `8c0f6f9e96` K02, `66c67d92ce` K03, `38932f3a21` K04, `f644f6d924` K05/K06, `4557c43e9c` Typecheck-Testfixes |
| Historische Referenz | `77fede61e61078bf702e1e59bcc80b94cd6613af` (nur lesend) |
| Vorläufer-Doku | `pQp/compaction-thresholds/{README,PLAN,INSTRUCTIONS,DEVELOPER,PAPER}.md`, `pQp/skill-adherence/{README,PLAN,INSTRUCTIONS,DEVELOPER,PAPER}.md` (Stand `publish/…` @ `84968efb94`, durch diesen Satz ersetzt) |
| Abschlussplan | [MAINTAINER-ABSCHLUSSPLAN.md](https://github.com/peterQpan/opencode/blob/6a8c4767087c7488d1ccf6bfe328b194b643cc8a/pQp/local-ceck-run/MAINTAINER-ABSCHLUSSPLAN.md) @ `9ee8c5ed1b`; Bericht [2026-12-24-compaction-abschluss.md](https://github.com/peterQpan/opencode/blob/6a8c4767087c7488d1ccf6bfe328b194b643cc8a/pQp/local-ceck-run/2026-12-24-compaction-abschluss.md) @ `6889987a33` |

Vor jeder späteren Einreichung auf dem dann aktuellen `dev` neu prüfen — die Abnahme
gilt für U zum Fetch-Zeitpunkt. Push/Merge/PR bleiben Sebastian-Aktionen.
