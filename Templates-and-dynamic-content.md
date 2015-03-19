The base for generated documents are Microsoft Word-Documents in their XML-format (.docx and .dotx). As Placeholder for the dynamic content the Microsoft Word Content-Controls are used. How you exactly use the Content-Controls you can read [[here | https://github.com/ofreivogel/wte4j/wiki/Wordtemplates]]. A specific dynamic content is identified by a unique-ID (java.lang.String).

The WteDataModel-instances created by the WteModelService are responsible for resolving these unique-IDs with the corresponding content. The WteModelService gets for the creation of WteDataModel-instance beside the specific date also a set of properties which are defined for each template.

## Document generation
![Document generation](https://github.com/ofreivogel/wte4j/blob/master/doc/images/GenerateDocument.png)

Um ein bestimmtes Dokument zu generieren wird zuerst im Repository die passende Vorlage (Template-Instanz) gesucht. Der Vorlage werden die Daten übergeben, welche den Inhalt definieren. Die Vorlage übergibt die Daten dem WteModelService. Dieser verarbeitet die Daten und kappselt sie in einem WteDataModel. Die Vorlage füllt dann ihre dynamischen Inhalte mit den Werten aus dem Modell ab und formatiert diese entsprechend. Für die Formatierung fragt die Vorlage die FormatterFactory nach passenden Formatter-Instanzen. (Siehe auch Eigene Formatter)

## Creating a template
![Creating a template](https://github.com/ofreivogel/wte4j/blob/master/doc/images/CreateNewTemplate.png)

Erstellen einer neuen Vorlage erfolgt über den TemplateBuilder. Dieser erstellt auf der Basis des definierten Datenmodells (Input-Typ und Properties) ein Basisvorlage. Dazu benutzt der Builder den WteModelService. Dieser liefert ihm die Elemente des Datenmodells(Schlüssel und Typ des Inhalts). Für jedes Element erstellt der Builder in der Basisvorlage ein Content-Control.