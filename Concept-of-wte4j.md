# The most important components
![Componentdiagramm](https://github.com/ofreivogel/wte4j/blob/master/doc/images/Components.png)
<table>
<tr>
<th>Name</th>
<th>Beschreibung</th>
</tr>
<tr>
<td>FormatterRegistry</td>
<td>Factory für Formatter. Formatter konvertieren Objekte in Text damit sie in eine Vorlage als Inhalt eingefügt werden können.</td>
</tr>
<tr>
<td>TemplateRepository</td>
<td>Verwaltet Templates. Über diese Komponente können Templates peristiert, gesucht, zum editieren gesperrt und wieder freigegeben werden.</td>
</tr>
<tr>
<td>TemplateBuilder</td>
<td>Erstellt ein Template mit einer Basisvorlage basierend auf dem definierten Datenmodell. Der WteModelService stellt passend zum definierten Datenmodell die dynamischen Inhalte zur Verfügung. Diese werden durch einen eindeutige ID identifiziert.</td>
</tr>
<tr>
<td>WteModelService</td>
<td>Stellt Informationen zu einem definierten Datenmodell zur Verfügung. Zudem ist der Service zuständig  für eine Vorlage den Input zu verarbeiten und in ein interenes Datenmodel zu transformieren . Abhängig von den zu verwendenden Daten können unterschiedliche Implementationen dieses Service verwendet werden.</td>
</tr>
<tr>
<td>Template</td>
<td>Repräsentiert eine einzelne Vorlage. Erstellt aus der Vorlagendefinition und übergebende Daten ein Dokument. Fragt den WteModelService die übergebenen Daten zu verarbeiten und in ein Internes Datenmodell zu kapseln.</td>
</tr>
</table>


# Templates and dynamic content
## Document generation
## Creating a template
