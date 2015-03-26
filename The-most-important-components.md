The core module of this project follows the structure shown in the diagram below. For a detailed description of each component refer to the following table.

![Componentdiagramm](https://github.com/wte4j/wte4j/blob/master/doc/images/Components.png)

<table>
<tr>
<th>Name</th>
<th>Beschreibung</th>
</tr>
<tr>
<td>FormatterRegistry</td>
<td>The FormatterRegistry is the factory for Formatters. Formatters convert objects into text. This text can be used to place into a template to get a readable document out of the data and the template.</td>
</tr>
<tr>
<td>TemplateRepository</td>
<td>Manages the templates. In this component templates one can make templates persistent, search for templates, check templates out for editing and check in templates for useage.</td>
</tr>
<tr>
<td>TemplateBuilder</td>
<td>The TemplateBuilder creates a raw template out of the defined data model. </td>
</tr>
<tr>
<td>WteModelService</td>
<td>The WteModelService prepares the dynamic content based on the data model. Additionally the WteModelService converts the content for a specific template into an internal Datamodel for a specific document. Depending on the used data it offers the possibility to implement different versions of the service.</td>
</tr>
<tr>
<td>Template</td>
<td>Represents a specific template. It creates a document out of the template and the corresponding data. The data is asked from the WteModelService.</td>
</tr>
</table>
