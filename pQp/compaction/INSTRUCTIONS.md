# Instructions für den Agenten: Compaction-Schwellen + Skill-Adherence einstellen

Diese Datei beschreibt **nur das Funktions- und Bedienwissen** für einen OpenCode-Agenten,
der beide Pakete korrekt konfiguriert. Kein Design, kein Veröffentlichungskontext.
Alle Einstellungen stehen in `opencode.json` (bzw. der vom User genutzten Config-Datei)
und werden **niemals** an den Provider gesendet — sie sind lokale Policy und werden
vor dem Request entfernt.

## Grundregeln

- Schwellen: Zusammenhang `E = min(B, T)`. `B` = bestehende Buffer-Grenze, unverändert.
  `T` ist nie größer als `B` — eine Schwelle kann Compaction nur **früher** auslösen.
- Skills: `compaction.skills` entscheidet **was** nach der Compaction erhalten bleibt.
  Default ist `"mode": "off"` (Verhalten wie upstream, keine Re-Injektion).
- **Nicht verwechseln:** `compaction.thresholds` / `compactionThreshold*` steuern
  **wann** kompaktiert wird. `compaction.skills` steuert **was** danach erhalten
  bleibt. `limit.input` ist das technische Request-Limit, `compaction.buffer` die
  Reserve — keines davon ist eine Auslöseschwelle. `context-usage` zeigt weiterhin `B`.

## Priorität der Schwellen (höchste zuerst)

| Priorität | Wo | Feld | Typ |
|---|---|---|---|
| 1 | `provider.<id>.models.<model>.settings` (ersetzt Provider-Ebene) | `compactionThreshold` | positive Ganzzahl (Input-Tokens) |
| 2 | `provider.<id>.models.<model>.settings` (ersetzt Provider-Ebene) | `compactionThresholdPercent` | `"1%"` bis `"99%"` |
| 3 | global `compaction.thresholds` | `[{ "context", "percent" }]` | `context` positive Ganzzahl, `percent` `"1%"` bis `"99%"` |
| 4 | nur `compaction.buffer` | – | bestehendes Verhalten |

Defaults ohne Konfiguration: `<=300000 → "80%"`, `<=600000 → "50%"`,
`<=1300000 → "30%"`, `<=5000000 → "12%"`, darüber `"12%"`. Die kleinste Klasse mit
`context >= Fenster` gewinnt; die Liste wird intern sortiert, Schreibreihenfolge egal.
`thresholds: []` ersetzt die Defaults vollständig (altes Verhalten).

## Felder der Skill-Adherence

| Feld | Default | Bedeutung |
|---|---|---|
| `mode` | `"off"` | `"off"`, `"big"` (alle geladenen Skills) oder `"custom"` (nur `include`) |
| `custom.include` | – | nicht-leere Liste von Skill-IDs; **Pflicht** bei `custom` |
| `warn` | `{ "notice": 10, "strong": 25, "stop": 50 }` | Skill-Anteil in % des geschätzten Gesamt-Kontexts; streng steigende Ganzzahlen, `stop <= 100` |
| `agents` | – | Map `agent-id → boolean`; ohne Eintrag sind Subagents aus, Main-Agents an |
| `big.followup` | `true` | akzeptiert, fest `true`: später geladene Skills werden immer mitgenommen |

## Wie der User es sagen kann → was der Agent tut

### Schwellen

| User-Äußerung (sinngemäß) | Aktion |
|---|---|
| „Kompaktiere bei 250k Tokens" | `settings.compactionThreshold: 250000` auf dem genannten Modell/Provider; ohne Modellbezug Provider-Ebene. |
| „Kompaktiere bei 50 % vom Fenster" | `compactionThresholdPercent: "50%"` setzen. |
| „Kleine Fenster bei 80 %, große bei 12 %" | `compaction.thresholds` mit passenden `context`-Grenzen global setzen. |
| „Wie vorher / ohne Klassen" | `compaction.thresholds: []` setzen. |
| „Mehr Reserve / später kompaktieren" | `compaction.buffer` erhöhen oder Schwelle anheben (nie über `B` hinaus wirksam). |
| „Dieses Modell soll anders als die anderen" | Feld auf Modellebene setzen; Modellwert ersetzt Providerwert. |

### Skills

| User-Intent (sinngemäß) | Aktion |
|---|---|
| „Skills nach Compaction behalten" | `compaction.skills.mode = "big"` setzen. |
| „Nur Skill-IDs X und Y behalten" | `mode = "custom"`, `custom.include = ["X", "Y"]`; IDs vorher gegen die Skill-Registry prüfen. |
| „Keine Skill-Wiederherstellung" | `mode = "off"` setzen oder den Block entfernen. |
| „Früher warnen/stoppen" | `warn` streng steigend setzen, z. B. `{ "notice": 5, "strong": 15, "stop": 30 }`. |
| „Auch für Subagent X" | `agents: { "X": true }` ergänzen. |
| „Skill Y in dieser Session weglassen / wieder aufnehmen" | **Keine Config-Änderung:** über das `skill`-Tool mit `action: "exclude"` bzw. `"include"` für die aktuelle Session festhalten (durable, nur diese Session, nicht vererbt). |

## Sauberes Pattern (einzuhaltende Reihenfolge)

### Schwellen

1. **Scope klären:** global, Provider oder konkretes Modell? Kein Feld raten.
2. **Eine Quelle pro Zweck:** absolute Tokens *oder* Prozent *oder* Klassen — keine
   drei widersprüchlichen Werte für denselben Zweck. Bei Mehrfachsetzung vorher die
   Prioritätstabelle prüfen.
3. **Klassen ordnen:** intern sortiert; kleinste deckende Klasse gewinnt, oberhalb
   der letzten gilt die letzte.
4. **Schwelle über `keep` halten:** Liegt `T` unter Systemprompt + `compaction.keep`,
   entsteht nach jeder Compaction sofort die nächste (im historischen 64k-Fall:
   25,6k Schwelle bei 15k `keep` = Schleife auf U *und* Schwellen-Stand; 38,4k war grün).
   Für `keep: 15000` also deutlich über ~20k wählen.
5. **Validieren:** Config-Normalisierung / `bun run check`. Ungültige Werte melden
   sich mit Feldpfad (`invalid [compaction, thresholds]`), keine Teilübernahme.
6. **Wenn der User nur „stell das optimal ein" sagt:** keine Zahl erfinden — die vier
   Default-Klassen sind bereits aktiv. Erst nach konkreter Angabe (Fenster, Modell,
   Zielwert) explizit schreiben.

### Skills

1. **Modus bestimmen:** `big` für „alles behalten", `custom` für explizite Auswahl,
   `off` zum Abschalten. Nie `custom` ohne `include` schreiben.
2. **IDs prüfen:** Für `custom` muss jede `include`-ID in der Skill-Registry existieren.
   Unbekannte IDs sind ein Config-Fehler mit Pfad
   `["compaction", "skills", "custom", "include"]` — nie still überspringen.
3. **Agent-Scope prüfen:** Subagent ohne `agents`-Opt-in = inaktiv; Main-Agent ist
   aktiv, sobald `mode != "off"`.
4. **Warnwerte konsistent halten:** `1 <= notice < strong < stop <= 100`, Ganzzahlen.
   Falsche Reihenfolge wird abgelehnt, nicht still gerundet/geklemmt.
5. **Halt honorieren:** Bei `stop` oder `total >= E` wird **nichts** injiziert. Der
   Hinweis nennt Namen, Token, Anteil und `E`. Nur wenn die `question`-Permission
   erlaubt ist, ruft der Agent `question` mit `multiple: true` und den Namen aus dem
   Hinweis; danach trägt er die Auswahl per `exclude`/`include` ein. Ist `question`
   nicht erlaubt: fail-closed melden, **kein** Dialogversuch und keine
   Question-Aufforderung als Text ausgeben.
6. **Wrapper nicht verändern:** Skills werden mit dem festen Präfix „already active,
   do not restart setup" injiziert. Kein Setup-Neustart, kein State-Wechsel.

## Beispiel: vollständige, gültige Config (beide Pakete)

```json
{
  "compaction": {
    "keep": { "tokens": 4000 },
    "thresholds": [
      { "context": 300000, "percent": "80%" },
      { "context": 600000, "percent": "50%" },
      { "context": 1300000, "percent": "30%" },
      { "context": 5000000, "percent": "12%" }
    ],
    "skills": {
      "mode": "custom",
      "custom": { "include": ["todo", "coding-best-practice"] },
      "warn": { "notice": 10, "strong": 25, "stop": 50 },
      "agents": { "general": true }
    }
  },
  "provider": {
    "ollama": {
      "models": {
        "ibm/granite4.1:3b": {
          "settings": {
            "compactionThresholdPercent": "60%"
          },
          "limit": { "context": 64000, "output": 4000 }
        }
      }
    }
  }
}
```

## Ungültige Werte (nie vorschlagen)

- `compactionThreshold`: `0`, negativ, Bruch, Zahlenstring, `"80%"`, `true`, `null`.
- `compactionThresholdPercent` / `percent`: `"0%"`, `"100%"`, nackte Zahl.
- `context`: `0`, negativ, fehlend; **ein** fehlerhafter Eintrag verwirft die gesamte
  `thresholds`-Liste.
- `mode` außerhalb `off`/`big`/`custom`; `custom` ohne nicht-leere `include`-Liste
  oder mit leeren Strings; `warn` nicht streng steigend, nicht ganzzahlig oder
  außerhalb `1..100`; `agents` mit Nicht-Boolean-Werten.

## Besondere Fälle

- **Native (provider-eigene) Compaction:** keine Re-Injektion, kein Stopp-Text —
  nur ein sachlicher Hinweis. Nie versuchen, native Fenster zu manipulieren.
- **Subagent ohne Opt-in:** kein Effekt, auch nicht durch Chat-Steuerung im Eltern-Kontext.
- **Bestehende Session, Config-Re­load:** Schwellen und Skills werden über den
  Live-Observer an aktive Sessions weitergereicht; `exclude`/`include`-Kontrollen
  bleiben sitzungslokal bestehen, bis die Gegensteuerung sie aufhebt.
