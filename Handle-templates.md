# Create a template
The wte4j creates a base template based on the defined data model. The easiest way to start with a template is to take the base template and manipulate in Microsoft Word. The base template contains all content-controls for all the data elements in the data model. The wte4j supports only the XML based Microsoft Word formats of the versions of Microsoft Office 2007 and above.

# Edit a template
## Placeholder for dynamic content
A placeholder for dynamic content is a content-control in a template. Content-controls are supported by Microsoft Office 2007 and above. Based on that fact a template can simply be edited by Microsoft Word in the version of Microsoft Office 2007 and above. Below an example of a content-control:

![content-control](https://github.com/wte4j/wte4j/blob/master/doc/images/content-control.png)
 
To create content-controls in Microsoft Word you have to activate the ribbon _Entwicklertools_. This ribbon can be found under _File > Options > Customize ribbon_.
At this stage of development wte4j supports only plaintext content-controls. The content-controls are allowed to be in the main, header and footer parts of a Microsoft Word document. You can copy & paste and move them as much you like.

The look and feel of the content is defined in the properties of a content-controls:

![content-control properties](https://github.com/wte4j/wte4j/blob/master/doc/images/content-control-properties.png)
 
## Format
Through a `format:` instruction you can add pre- or selfdefined Formatters for the dynamic content:

### Format Numbers
Numbers in a template can be formatted as follows:

    format:number([fractionDigits, Zahl)])
    format:number([fractionDigits, Zahl],[groupThousends,{true/false}])

With the fractionDigits you can define how many decimal places should be used and with the groupThousends you can activate the group by 1000 view.

### Format date and time
The following predefined Formatter are supported:

    format:date([style, {short, medium, long}]) 
    format:time([style, {short, medium, long}])
    format:dateTime([dateStyle, {short, medium, long}], 
                     timeStyle, {short, medium, long}])

short, medium, long are predefined date and time formats by Microsoft Word. Furthermore you can format date and time values with fixed patterns (cf. java.text.SimpleDateFormat):

    format:customDateTime([pattern])
    format:number(fractionDigits, groupThousends)

### Format text
Content Controls can use text formats like **bold**, _italic_, color usw. like every other text in Microsoft Word document. This formats will also be used for the document generation.

### Content-controls after document generation
The content-controls are not replace by the dynamic content. There is only a change in the way they are displayed by setting the attribute "show" to "Bounding Box". Based on that fact the configuration of the content-control still exists only the content-controls marker are hidden and the dynamic content is displayed as simple text.

# Manage templates
The wte4j admin GUI is used to manage the persistent templates. All templates are displayed in a table. You can see the name of the template, the date of the last change, the last editor/author and if the template is locked for editing the username who is locking the template. And in the last column you have the button to get a menu for all the actions you have to manipulate the templates.

![Admin UI](https://github.com/wte4j/wte4j/blob/master/doc/images/wte4j-admin-UI.png)
 
## Functions on a template

![Contextmenu](https://github.com/wte4j/wte4j/blob/master/doc/images/wte4j-admin-UI_contextmenu.png)
 
**Download Template:** downloads the active template to your local machine. 

**Update Template:** updates the existing template. If the template is locked by another user, there will be an exception displayed.

**Lock Template:** locks a template for edit. Only the user who locked the template can now edit and also unlock it.

**Unlock Template:** unlocks a template.

**Delete Template:** deletes a template after confirming.