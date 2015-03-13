# The most important components
![Componentdiagramm](https://github.com/ofreivogel/wte4j/blob/master/doc/images/Components.png)
|Name|Beschreibung|
-------------------
|FormatterRegistry|Factory für Formatter. Formatter konvertieren Objekte in Text damit sie in eine Vorlage als Inhalt eingefügt werden können.|
TemplateRepository	Verwaltet Templates. Über diese Komponente können Templates peristiert, gesucht, zum editieren gesperrt und wieder freigegeben werden.
TemplateBuilder	Erstellt ein Template mit einer Basisvorlage basierend auf dem definierten Datenmodell. Der WteModelService stellt passend zum definierten Datenmodell die dynamischen Inhalte zur Verfügung. Diese werden durch einen eindeutige ID identifiziert.
WteModelService	Stellt Informationen zu einem definierten Datenmodell zur Verfügung. Zudem ist der Service zuständig  für eine Vorlage den Input zu verarbeiten und in ein interenes Datenmodel zu transformieren . Abhängig von den zu verwendenden Daten können unterschiedliche Implementationen dieses Service verwendet werden.
Template	Repräsentiert eine einzelne Vorlage. Erstellt aus der Vorlagendefinition und übergebende Daten ein Dokument. Fragt den WteModelService die übergebenen Daten zu verarbeiten und in ein Internes Datenmodell zu kapseln.
|--
# Templates and dynamic content
## Document generation
## Creating a template
# Glossary