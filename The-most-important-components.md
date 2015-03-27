The core module of this project follows the structure shown in the diagram below. For a detailed description of each component refer to the following table.

![Componentdiagramm](https://github.com/wte4j/wte4j/blob/master/doc/images/Components.png)

<table>
<tr>
<th>Name</th>
<th>Description</th>
</tr>
<tr>
<td>FormatterRegistry</td>
<td>The FormatterRegistry is a Formatter factory. Formatters convert java objects into text that is used to replace placeholders in templates.</td>
</tr>
<tr>
<td>TemplateRepository</td>
<td>This component enables the storage and retrieval of templates.</td>
</tr>
<tr>
<td>TemplateBuilder</td>
<td>The TemplateBuilder creates a raw template out of a specified data model. </td>
</tr>
<tr>
<td>WteModelService</td>
<td>The WteModelService prepares the dynamic content based on data models and defines how to implement a new data model source.</td>
</tr>
<tr>
<td>Template</td>
<td>Represents a specific template. It creates a document out of the template and the corresponding data. The data is asked from the WteModelService.</td>
</tr>
</table>
