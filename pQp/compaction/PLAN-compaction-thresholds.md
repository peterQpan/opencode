# Plan: Modellabhängige Compaction-Schwellen (Teilplan Schwellen)

Stand 2026-12-24 · Eigener Plan nur für dieses Paket, sauber getrennt vom
Skill-Adherence-Plan (`PLAN-skill-adherence.md`); Gesamtübersicht: `PLAN.md`.
Abgeleitet aus `pQp/compaction-thresholds/PLAN.md` (Vorläufer @ `84968efb94`) und dem,
was tatsächlich gebaut und abgenommen wurde. Details: `PAPER-compaction-thresholds.md`,
`DEVELOPER.md`; Belege: [2026-12-24-compaction-abschluss.md](https://github.com/peterQpan/opencode/blob/6a8c4767087c7488d1ccf6bfe328b194b643cc8a/pQp/local-ceck-run/2026-12-24-compaction-abschluss.md) (K07, K09, §4).

## Ziel

Optionale, lokale Auslöseschwelle `E = min(B, T)` für automatische Compaction,
konfigurierbar über Kontextklassen global sowie absolute Token-/Prozentwerte pro
Provider und Modell. `B` bleibt die unveränderliche Overflow-Grenze aus
`calculateCeiling`; `E` darf `B` nie überschreiten.

## Was wir gemacht haben (Reihenfolge)

1. **Schema (`packages/schema`)**: `Threshold` + `compaction.thresholds`;
   `compactionThreshold` (`PositiveInt`) und `compactionThresholdPercent`
   (`Percent`) in `Provider.Settings`; beide in `Model.Settings` aufgenommen.
   — gepinntes T `1ca4558371`, unverändert übernommen.
2. **Auflösung (`packages/core`)**: `DEFAULT_THRESHOLDS`, `triggerCeiling`,
   `thresholdTokens`, `shareTokens` in `session/compaction.ts`; Werte auf
   `model-resolver.ts:Resolved` getragen. Klassen: 300k/80 %, 600k/50 %,
   1,3M/30 %, 5M/12 %.
3. **Konfigurationsfluss**: `config/normalize.ts` dekodiert `thresholds` (ganzes
   Feld bei Fehler verwerfen, Pfad `[compaction, thresholds]`);
   `config/plugin/observers.ts` reicht sie an den Compaction-Service weiter.
4. **Anschluss**: `due()` und Hintergrund-Vorbereitung auf `triggerCeiling`
   umgestellt; `selectModel`-Budget bei `B` belassen. Beide Pfade rufen denselben
   Wert ab — kein Auseinanderlaufen von Auslösung und Vorbereitung.
5. **Doku**: `services/site/src/docs/content/compaction.mdx` ohne neue Überschriften
   ergänzt (17 Übersetzungen bleiben strukturgültig).
6. **Tests**: Akzeptanzmatrix C01–C06/K09, Schema-Ablehnungsfälle, Normalisierung,
   bestehende Compaction-Suiten.
7. **Abschluss-Fix (Test-only, `90735f9b7f`)**: Der U-Ära-Test
   `ConfigObservers.compaction > merges settings and reloads changed config` war
   gegen das freigegebene T-Design stale (er maß `B`, mit Default-Klassen deckelt
   aber `E`). Fix: `thresholds: []` in jedem Reload-Dokument — ein Reload appliziert
   ab den Initial-Settings (mit Default-Klassen), sonst maskiert die 80-%-Klasse bei
   100k-Fenster den Buffer-Effekt. Auf T rot / U grün reproduziert, danach grün auf
   T und kombiniert. **Keine Produktänderung.**

## Abnahmekriterien und Ergebnis

- `E = min(B, T)` in beiden Pfaden; unbekanntes Fenster → `E = B`.
- Priorität: absoluter Wert > Modell-Prozent > Klasse > Buffer; Modell > Provider.
- Kleinste deckende Klasse gewinnt, Reihenfolge der Liste irrelevant;
  `thresholds: []` = exakt altes Verhalten.
- Ungültige Werte scheitern sichtbar mit Feldpfad, keine teilweise Übernahme.
- Keine neuen Felder im Provider-Request (`nativeSettings` entfernt beide Felder).
- **K09 PASS:** alle 6 Matrixzeilen exakt (64k ohne Buffer 48000/48000; 64k `"15%"`
  54400/51200; 1M Default 850000/300000; 1M `[]` 850000/850000; 1M absolut 900000 →
  850000/850000; unbekanntes Fenster absolut 250000 → Infinity/Infinity mit gültiger
  Form `{context:0, output:32000, input:undefined}`), plus Klassengrenzen, >5M bei
  12 %, Reihenfolge-Unabhängigkeit, `thresholds: DEFAULT_THRESHOLDS` als Startzustand.
- **K07 PASS (eingegrenzt):** Der historische Wiederholungsfall (Schwelle 25600 <
  Systemprompt 16000 + `keep` 15000) wiederholt sich auf U (äquivalenter Buffer) und
  auf diesem Stand **identisch** (26000 → 28091 → 28078, Cap 3 Zyklen) —
  physikalische Untergrenze, kein Schwellen-Defekt. Kontrollen (`thresholds: []`,
  höheres Ziel) brechen sofort ab. Keine neue Heuristik, keine
  Schleifenfreiheits-Behauptung jenseits des historischen Falls.
- Deterministisch (dieses Paket allein): Schema-Thresholdtest 4 pass; Core fokussiert
  inkl. `config/compaction.test.ts` 132 pass; `bun run check` 35/35; Site
  Typecheck/Translations/Build exit 0.

## Provenienz

| Item | Wert |
|---|---|
| Vorläufer-Plan | `pQp/compaction-thresholds/PLAN.md` (Stand `publish/compaction-thresholds` @ `84968efb94`) |
| Gepinntes T | `1ca4558371e23b81c60b6131e6432f313c993fbb` |
| Final | Branch `compaction-thresholds` @ `90735f9b7f53550d0bc6f26510e4dd5eaf140423` = T + 1 Test-Commit |
| Basis | U `8d3fd1b49fa0bb8104e7e36d9cb8fdb79dac12dc` (= `upstream/dev` zum Fetch-Zeitpunkt) |
| Diff | `U..T_FINAL`: 13 Pfade (12 original aus T + der begründete Test-Fix), keine `pQp/`-Dateien |

## Bewusste Grenzen

- Default-Klassen sind ohne Opt-in aktiv (Absicht); `thresholds: []` ist der Rückweg.
- Eine Schwelle unter Systemprompt + `keep` verursacht Wiederholungen (K07) —
  Fehlkonfiguration, kein Loop-Bug; ein Fortschritts-Guard wäre eine Produktentscheidung.
- `context-usage` zeigt weiterhin `B`. Native Compaction/`keep`/`summarize` unberührt.
- Abnahme gilt für U zum Fetch-Zeitpunkt; vor Einreichung auf aktuellem `dev` neu prüfen.
