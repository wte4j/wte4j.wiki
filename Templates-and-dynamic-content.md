The base for generated documents are Microsoft Word-Documents in their XML-format (`.docx` and `.dotx`). Content controls are used as placeholders for the dynamic content. Go [[here | Handle templates]] for a detailed guide on content controls. 

Each dynamic content is identified by a unique ID (`java.lang.String`). The WteDataModel instances created by the WteModelService are responsible for resolving these IDs with the corresponding content. To customize the creation of a WteDataModel, the WteModelService accepts a set of properties which can be defined for each template.

## Document generation

To generate a document, wte4j will perform these steps:
- look up the correct template instance in the repository
- retrieve the data needed to fill in the template
- use a WteModelService to encapsulate the received data in a WteDataModel
- fill the dynamic content into the template and apply the correct formats (read more about [[formatters | Own Formatters]])

![Document generation](https://github.com/wte4j/wte4j/blob/master/doc/images/GenerateDocument.png)

## Creating a template

The creation of a new template is done by using the TemplateBuilder. The TemplateBuilder creates on the base of the defined data model (input types and properties) a base-template. The TemplateBuilder uses the WteModelSerivce for this purpose. The WteModelService delivers the elements of the data model (keys and content typs) to the TemplateBuilder. For every element the TemplateBuilder creates a content control in the base template. The base template can now be edited in Microsoft Word.

![Creating a template](https://github.com/wte4j/wte4j/blob/master/doc/images/CreateNewTemplate.png)