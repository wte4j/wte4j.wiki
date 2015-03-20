The base for generated documents are Microsoft Word-Documents in their XML-format (.docx and .dotx). As Placeholder for the dynamic content the Microsoft Word Content-Controls are used. How you exactly use the Content-Controls you can read [[here | https://github.com/ofreivogel/wte4j/wiki/Wordtemplates]]. A specific dynamic content is identified by a unique-ID (java.lang.String).

The WteDataModel-instances created by the WteModelService are responsible for resolving these unique-IDs with the corresponding content. The WteModelService gets for the creation of WteDataModel-instance beside the specific date also a set of properties which are defined for each template.

## Document generation
![Document generation](https://github.com/ofreivogel/wte4j/blob/master/doc/images/GenerateDocument.png)

To generate a specific document wte4j first looks up the correct template-instance in the repository.
After that data will be added to the template. The template transfers the data in the third step to the WteModelService. The WteModelService encapsulates the received data in a WteDataModel. The Template fills the dynamic content into the template and adds the defined formats. The correct formats asks the template the FormatterFactory for matching Formatter-instances (checkout [[Own Formatters | https://github.com/ofreivogel/wte4j/wiki/Own Formatters]] for more information).

## Creating a template
![Creating a template](https://github.com/ofreivogel/wte4j/blob/master/doc/images/CreateNewTemplate.png)

The creation of a new template is done by using the TemplateBuilder. The TemplateBuilder creates on the base of the defined data model (inputtyps and properties) a base-template. The TemplateBuilder uses the WteModelSerivce for this purpose. The WteModelService delivers the elements of the data model (keys and content typs) to the TemplateBuilder. For every element the TemplateBuilder creates a content control in the base template. The base template can now be edited in Microsoft Word.