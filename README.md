# printdesign

Ein Skill für Claude, der Print- und Editorial-Design auf dem Niveau eines erfahrenen Kommunikationsdesigners anleitet – werkzeugunabhängig in InDesign, Affinity, Illustrator, Scribus, HTML/CSS-zu-PDF oder Claude Design.

Er verbindet drei Dinge:

1. **Einen Prozess** in sieben Schritten: Anforderungen klären, Briefing, Inhaltsarchitektur, Design-System, Bauplan, Gestaltung, Review.
2. **Grundregeln**, die messbar sind: Leseart, Grundlinienraster, Gradskala, Weißraum, Bildformate, deutsche Mikrotypografie, CMYK und PDF/X-4.
3. **Einen Meister-Kanon**: die Prinzipien von über 30 prägenden Gestalter:innen der letzten 100 Jahre – von Tschichold, Müller-Brockmann und Vignelli bis Willberg, Fleckhaus und Hara –, übersetzt in Regeln und Review-Fragen. Dazu eine Tabelle, die entscheidet, welche Haltung gewinnt, wenn sich die Meister widersprechen.

## Für wen

- Designer:innen, die mit Claude Drucksachen entwerfen oder prüfen
- Selbstständige und kleine Teams ohne eigene Grafikabteilung
- Alle, die eine fremde Drucksache vor dem Druck kritisch prüfen lassen wollen

## Was er kann

- **Neues Projekt:** vom Briefing bis zur druckfertigen PDF/X-4-Datei
- **Bestehende Drucksache ändern:** verkürzter Prozess, vollständiges Review
- **Nur Review:** Befundliste nach Muss/Soll mit konkreten Maßnahmen

Produkte: Flyer, Falzflyer, Plakat, Broschüre, Magazin, Buch, Visitenkarte, Briefbogen (DIN 5008), Urkunde, Einladung und andere Drucksachen.

## Installation

**Claude (Web, Desktop, Mobile):** Die Datei `printdesign.skill` aus den Releases herunterladen – oder den Ordner `printdesign/` als ZIP packen – und in den Skill-Einstellungen von Claude hochladen. Je nach Organisation kann das Hochladen eigener Skills eingeschränkt sein.

**Claude Code:** Den Ordner `printdesign/` nach `~/.claude/skills/` kopieren (für alle Projekte) oder nach `.claude/skills/` im jeweiligen Projekt.

```bash
git clone https://github.com/<dein-account>/printdesign.git
cp -r printdesign/printdesign ~/.claude/skills/
```

Der Skill wird automatisch genutzt, sobald eine Aufgabe nach Drucksache, Layout, Typografie oder Druckvorstufe klingt. Ausdrücklich aufrufen geht auch: „Nutze den printdesign-Skill …“.

## Aufbau

```
printdesign/
├── SKILL.md                         Einstieg, Rangfolge, Prozess, zehn Kernregeln
└── references/
    ├── 01-prozess.md                Die sieben Schritte im Detail
    ├── 02-grundregeln.md            Leseart, Raster, Typografie, Layout, Bild, Formate
    ├── 03-meister-kanon.md          30+ Gestalter:innen als Linsen, Konfliktpaare, Quellen
    ├── 04-farbe-druckvorstufe.md    CMYK, ECI-Profile, Preflight, PDF/X-4
    ├── 05-mikrotypografie-deutsch.md Striche, Anführungszeichen, Umbruch, Zahlen
    ├── 06-werkzeuge.md              Umsetzung in InDesign, Affinity, Illustrator, Scribus, HTML/CSS, Claude Design
    └── 07-design-system-vorlage.md  Vorlage für Kunden-Design-Systeme und farben.json
```

## Grenzen

- Die Gestalter:innen im Kanon sind **Denkwerkzeuge, keine Stilvorlagen**. Der Skill bildet keine Werke nach.
- Pflichtangaben werden geprüft und benannt – das ist **kein Rechtsrat**.
- Die Farb- und Normangaben beziehen sich auf Europa bzw. Deutschland (ECI-Profile, DIN 5008). Für andere Märkte gelten die dortigen Standards; der Skill fragt danach.
- Das Datenblatt der Druckerei hat immer Vorrang.

## Mitmachen

Verbesserungen sind willkommen – besonders Werkzeug-Hinweise für weitere Programme, Mikrotypografie für andere Sprachen und Korrekturen an Normwerten. Bitte als Pull Request mit kurzer Begründung und, wo möglich, Quelle.

## Lizenz

MIT – siehe `LICENSE`. Die zitierten Bücher und Werke gehören ihren Urheber:innen; der Skill fasst Prinzipien in eigenen Worten zusammen.
