The base for generated documents are Microsoft Word-Documents in their XML-format (.docx and .dotx). As Placeholder for the dynamic content the Microsoft Word Content-Controls are used. How you exactly use the Content-Controls you can read [[here | https://github.com/ofreivogel/wte4j/wiki/Wordtemplates]].

Als Vorlagen für die zu generierenden Dokumente dienen Word-Dokumente im XML-Format (docx und dotx). Als Marker für dynamische Inhalte werden Content-Controls eingesetzt. Die Verwendung dieser Content-Controls wird hier erklärt: Wordvorlagen. Ein dynamischer Inhalt wird durch einen eindeutigen Schlüssel (java.lang.String) identifiziert.

Auflösung des Schlüssels  zum passenden Inhalt ist Aufgabe der WteDataModel-Instanzen, welche der WteModelService erstellt. Dieser erhält zur Erstellung eines WteDataModel-Instanz neben den übergebenden Daten eine Liste von Properties. Diese Properties werden pro Vorlage definiert.

## Document generation
![Document generation](https://github.com/ofreivogel/wte4j/blob/master/doc/images/GenerateDocument.png)

Um ein bestimmtes Dokument zu generieren wird zuerst im Repository die passende Vorlage (Template-Instanz) gesucht. Der Vorlage werden die Daten übergeben, welche den Inhalt definieren. Die Vorlage übergibt die Daten dem WteModelService. Dieser verarbeitet die Daten und kappselt sie in einem WteDataModel. Die Vorlage füllt dann ihre dynamischen Inhalte mit den Werten aus dem Modell ab und formatiert diese entsprechend. Für die Formatierung fragt die Vorlage die FormatterFactory nach passenden Formatter-Instanzen. (Siehe auch Eigene Formatter)

## Creating a template
![Creating a template](https://github.com/ofreivogel/wte4j/blob/master/doc/images/CreateNewTemplate.png)

Erstellen einer neuen Vorlage erfolgt über den TemplateBuilder. Dieser erstellt auf der Basis des definierten Datenmodells (Input-Typ und Properties) ein Basisvorlage. Dazu benutzt der Builder den WteModelService. Dieser liefert ihm die Elemente des Datenmodells(Schlüssel und Typ des Inhalts). Für jedes Element erstellt der Builder in der Basisvorlage ein Content-Control.