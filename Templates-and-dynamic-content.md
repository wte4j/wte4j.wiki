The base for generated documents are Microsoft Word-Documents in their XML-format (.docx and .dotx). As Placeholder for the dynamic content the Microsoft Word Content-Controls are used. How you exactly use the Content-Controls you can read [[here | https://github.com/ofreivogel/wte4j/wiki/Wordtemplates]]. A specific dynamic content is identified by a unique-ID (java.lang.String).

The WteDataModel-instances created by the WteModelService are responsible for resolving these unique-IDs with the corresponding content. The WteModelService gets for the creation of WteDataModel-instance beside the specific date also a set of properties which are defined for each template.

## Document generation
![Document generation](https://github.com/ofreivogel/wte4j/blob/master/doc/images/GenerateDocument.png)

To generate a specific document wte4j first looks up the correct template-instance in the repository.
After that data will be added to the template. The template transfers the data in the third step to the WteModelService. The WteModelService encapsulates the recieved data in a WteDataModel. The Template fills the dynamic content into the template and adds the defined formats. The correct formats asks the template the FormatterFactory for matching Formatter-instances (checkout [[Own Formatters | https://github.com/ofreivogel/wte4j/wiki/Own Formatters]] for more information).

## Creating a template
![Creating a template](https://github.com/ofreivogel/wte4j/blob/master/doc/images/CreateNewTemplate.png)

The creation of a new template is done by using the TemplateBuilder. The TemplateBuilder creates on the base of the defined datamodel (inputtyps and properties) a base-template.
Erstellen einer neuen Vorlage erfolgt über den TemplateBuilder. Dieser erstellt auf der Basis des definierten Datenmodells (Input-Typ und Properties) ein Basisvorlage. Dazu benutzt der Builder den WteModelService. Dieser liefert ihm die Elemente des Datenmodells(Schlüssel und Typ des Inhalts). Für jedes Element erstellt der Builder in der Basisvorlage ein Content-Control.