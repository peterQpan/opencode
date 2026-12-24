# Package: Compaction-Schwellen + Skill-Adherence (konsolidierter Stand)

Stand 2026-12-24 · Branches `compaction-thresholds` @ `90735f9b7f` und
`compaction-skills` @ `4557c43e9c` (gestackt) · Basis `upstream/dev` @ `8d3fd1b49f`.
Dieser Satz ersetzt die Einzel-Sätze in `pQp/compaction-thresholds/` und
`pQp/skill-adherence/` (alter Stand `publish/…` @ `84968efb94`).

## Die zwei Probleme

**1 · Wann kompaktiert wird.** OpenCode kompaktiert am gepufferten Prompt-Deckel:
Fenster minus `buffer`. Dieselbe relative Auslastung gilt für 250k- und
4M-Fenster. Zu früh bei großen Fenstern (Kosten), zu spät bei kleinen —
und `buffer` verschiebt zugleich die Request-Grenze, taugt also nicht als
früherer Auslöser.

**2 · Was verloren geht.** Nach der Compaction überlebt ein geladener Skill
höchstens als Name oder Pfad in der Zusammenfassung. Eine harte Instruktion
(TODO-Zustandsautomat, Coding-Regeln) wird still zu einer Option. Das eigentliche
Problem ist nicht „Text verloren", sondern **Statusverlust ohne Fehlermeldung**.
Naives Re-Injizieren aller Skill-Texte erzeugt das nächste Problem: Die Texte
selbst füllen den Kontext und können die nächste Compaction sofort auslösen.

## Was wir uns dabei gedacht haben

- **Schutz bleibt, Auslösung wird früher:** `E = min(B, T)`. `B` (`calculateCeiling`)
  darf nie nach oben verschoben werden; `T` darf nur früher auslösen.
- **Klassen statt Modellnamen:** Vier Default-Kontextklassen decken die realen
  Fenster-Cluster ab; neue Modelle sind ab Tag eins sinnvoll konfiguriert.
- **Volle Texte, fester Wrapper:** Skills kehren wortgleich zurück, mit konstanter
  Zeile „already active, do not restart". Systemprompt und Prompt-Cache bleiben stabil,
  kein Setup-Neustart.
- **Config ist die einzige Quelle:** `compaction.thresholds`, `compactionThreshold*`
  und `compaction.skills` — kein Frontmatter, keine implizite Liste, keine Heuristik.
- **Zwei Schleifenschutz-Grenzen:** Warnleiter 10/25/50 % auf einem gemeinsamen
  Nenner (`total` inkl. geplanter Skill-Texte) plus hartes `total >= E`. Im Stopp
  wird nichts injiziert.
- **Lokale Policy bleibt lokal:** Alle Steuerfelder werden vor dem Provider-Request
  entfernt und nie an die Inferenz-API gesendet.

## Was du als User bekommst

**Schwellen**
1. Sofort bessere Defaults ohne Config: ≤300k → 80 %, ≤600k → 50 %, ≤1,3M → 30 %,
   ≤5M → 12 % (darüber 12 %).
2. Eigene Klassen global über `compaction.thresholds`; `thresholds: []` stellt exakt
   das alte Verhalten wieder her.
3. Feinsteuerung pro Provider/Modell: `compactionThreshold` (absolute Tokens) oder
   `compactionThresholdPercent` (`"1%"`–`"99%"`). Priorität: absolut > Prozent >
   Klasse > `buffer`; Modellwert ersetzt Providerwert.
4. Fail-loud: `0`, negative, `"0%"`/`"100%"`, fehlende oder fehlerhafte Klassen →
   sichtbare Diagnose mit Feldpfad, keine teilweise Übernahme.

**Skill-Adherence**
5. Sicher per Default: ohne `compaction.skills` ändert sich nichts (`off`).
6. Ein Schalter für volle Treue: `"mode": "big"` behält jeden geladenen Skill
   wortgleich im Kontext; `"mode": "custom"` mit `include` exakt die genannten IDs
   (unbekannte IDs sind ein sichtbarer Config-Fehler).
7. 50 %-Halt mit Nutzerwahl: Hinweis mit Namen, Token, Anteil und `E`; der Agent ruft
   `question` (`multiple: true`) — nur mit Permission, sonst fail-closed ohne Dialog.
8. Chat-Steuerung pro Session: „Skill X in dieser Session weglassen/wieder aufnehmen"
   wirkt durable über `exclude`/`include`-Kontrollen, wird nicht vererbt.
9. Neue Skills werden in `big` automatisch mitgenommen; Subagents bleiben aus,
   außer explizitem Opt-in per Agent-ID.

### Schnellbeispiel (beide Pakete)

```json
{
  "compaction": {
    "thresholds": [
      { "context": 300000, "percent": "80%" },
      { "context": 600000, "percent": "50%" },
      { "context": 1300000, "percent": "30%" },
      { "context": 5000000, "percent": "12%" }
    ],
    "skills": {
      "mode": "big",
      "warn": { "notice": 10, "strong": 25, "stop": 50 },
      "agents": { "general": true }
    }
  },
  "provider": {
    "example": {
      "models": {
        "small": { "settings": { "compactionThresholdPercent": "50%" } },
        "large": { "settings": { "compactionThreshold": 250000 } }
      }
    }
  }
}
```

## Wichtige Hinweise

- **Schwelle nicht zu niedrig setzen:** Liegt `T` unter Systemprompt + `compaction.keep`,
  folgt direkt nach jeder Compaction die nächste (in der Abschlussprüfung auf U und
  Schwellen-Stand identisch reproduziert: physikalische Untergrenze, kein Defekt —
  K07). Deutlich über `keep` bleiben.
- **Nativer Modus:** Keine Re-Injektion — die Compaction gehört dem Provider. Es wird
  genau ein sachlicher Hinweis publiziert, nie ein Stopp-Forderungstext (K03).
- **`context-usage`-Anzeige** nutzt weiterhin `B`, nicht `E`. `keep` und `summarize`
  bleiben unberührt: die Schwelle entscheidet nur *wann*, der Skill-Modus nur *was*
  danach erhalten bleibt.
- **Bekannte Fremdbefunde:** Zwei `PluginSupervisor`-Tests scheitern identisch auf
  unverändertem U (BASELINE, K08); der Full-Core-Lauf ist deshalb **nicht**
  als fehlerfrei zu bezeichnen (Abschlussbericht §4).
- **Wie stelle ich das ein?** Sag deinem Agenten, was du willst („kompaktiere bei
  250k", „50 % für dieses Modell", „Skills nach Compaction behalten", „nur X und Y").
  Die exakte Steuerung steht in `INSTRUCTIONS.md`.

## Stand der Abnahme

Alle Akzeptanzpunkte K01–K09 und die Zusatzverträge sind mit Belegen abgeschlossen;
einzige offene Fremdbefunde sind die Supervisor-Baseline (K08) und die eingegrenzte
K07-Aussage (nur historischer Fall, keine allgemeine Schleifenfreiheit).
Details: [2026-12-24-compaction-abschluss.md](https://github.com/peterQpan/opencode/blob/6a8c4767087c7488d1ccf6bfe328b194b643cc8a/pQp/local-ceck-run/2026-12-24-compaction-abschluss.md), Plan: `PLAN.md`, Review: `DEVELOPER.md`.

## Verwandte Dokumente

- `PAPER-compaction-thresholds.md` — wann: Problem, Denkweg, Begründung (unverändert übernommen)
- `PAPER-skill-adherence.md` — was bleibt: Begründung der Skill-Adherence (unverändert übernommen)
- `PLAN.md` — konsolidierter Gesamtplan (Umsetzungsreihenfolge und Abnahmekriterien)
- `PLAN-compaction-thresholds.md` — eigener Plan nur für die Schwellen-Entwicklung
- `PLAN-skill-adherence.md` — eigener Plan nur für die Skill-Adherence-Entwicklung
- `INSTRUCTIONS.md` — wie der Agent die Einstellungen korrekt setzt
- `DEVELOPER.md` — Architektur, Dateien, Tests, PR-Review-Leitfaden
- [2026-12-24-clean-branches-verification.md](https://github.com/peterQpan/opencode/blob/6a8c4767087c7488d1ccf6bfe328b194b643cc8a/pQp/local-ceck-run/2026-12-24-clean-branches-verification.md) — vorheriges Verifikationsprotokoll (unverändert)
- [2026-12-24-compaction-abschluss.md](https://github.com/peterQpan/opencode/blob/6a8c4767087c7488d1ccf6bfe328b194b643cc8a/pQp/local-ceck-run/2026-12-24-compaction-abschluss.md) — Abschlussbericht K01–K09 mit Belegen
