# immoJUMP Pipelines

YAML-Pipelines (Prozesse) für Immobilieninvestoren – bereitgestellt von [immoJUMP](https://immojump.com/).

Diese Sammlung enthält vordefinierte Prozess-Pipelines für den gesamten Lebenszyklus einer Immobilieninvestition in Deutschland. Jede Pipeline beschreibt die einzelnen Phasen, Aufgaben und Automatisierungsschritte, die über das [n8n-nodes-immojump](https://github.com/immoJUMP/n8n-nodes-immojump) Community-Node in n8n importiert und ausgeführt werden können.

## Verfügbare Pipelines

| Datei | Beschreibung |
|-------|--------------|
| [`pipelines/immobilien-akquisition.yml`](pipelines/immobilien-akquisition.yml) | Immobilienakquisition – von der ersten Kontaktaufnahme bis zum Kaufabschluss |
| [`pipelines/due-diligence.yml`](pipelines/due-diligence.yml) | Due-Diligence-Prüfung – rechtliche, technische und wirtschaftliche Prüfung |
| [`pipelines/finanzierung.yml`](pipelines/finanzierung.yml) | Finanzierungsprozess – Bankgespräche, Kreditanträge und Abschluss |
| [`pipelines/mietverwaltung.yml`](pipelines/mietverwaltung.yml) | Mietverwaltung – Mieterauswahl, Vertragsabschluss und laufende Verwaltung |
| [`pipelines/exit-strategie.yml`](pipelines/exit-strategie.yml) | Exit-Strategie – Vorbereitung und Durchführung des Verkaufs einer Immobilie |

## Aufbau einer Pipeline

Jede Pipeline-Datei ist nach folgendem Schema aufgebaut:

```yaml
name: Name der Pipeline
description: Kurzbeschreibung des Prozesses
version: "1.0"
trigger:          # n8n-kompatibler Auslöser
stages:           # Liste der Phasen
  - name: Phasenname
    status: immoJUMP-Status  # Wert aus /api/statuses/statuses
    tasks:        # Aufgaben innerhalb der Phase
      - name: Aufgabenname
        type: action | notification | check
        automation: optionaler n8n-Schritt
```

## Verwendung mit n8n

1. Installiere den [immoJUMP Community-Node](https://github.com/immoJUMP/n8n-nodes-immojump) in deiner n8n-Instanz.
2. Richte deine immoJUMP-Zugangsdaten unter **Credentials → immoJUMP API** ein.
3. Importiere die gewünschte Pipeline-YAML-Datei und verknüpfe die Schritte mit dem immoJUMP-Node.

## Lizenz

[MIT](LICENSE)