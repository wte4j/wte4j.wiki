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
    format:dateTime([dateStyle, (short, medium, long)], 
                     dateStyle, (short, medium, long)])

short, medium, long are predefined date and time formats by Microsoft Word. Furthermore you can format date and time values with fixed patterns (cf. java.text.SimpleDateFormat):

    format:customDateTime([pattern])
    format:number(fractionDigits, groupThousends)

### Textformatierungen
Content Controls can use textformats like **bold**, _italic_, <span color=rgb(0,128,0)>color</span> usw. like every other text in Microsoft Word document. This formats will also be used for the document genereation.

### Platzhalter nach der Dokumentengenerierung
Die Content Controls werden nicht entfernt sondern nur deren Inhalt ersetzt. Dabei wird die Darstellung der Elemente angepasst und das Attribut Show as wird auf Bounding Box gesetzt. Dadurch bleibt die Konfiguration erhalten, aber die Platzhalter-Markierungen sind verborgen und der eingefügte Inhalt wird als normaler Text dargestellt.

# Vorlagen verwalten
wte4j bietet ein GUI zur Verwaltung der gespeicherten Vorlagen. Die Vorlagen werden in einer Tabelle dargestellt. Es wird der Name des Dokuments, das Änderungsdatum, der Bearbeiter/Author und falls gesperrt der sperrende Benutzer angezeigt. Zudem steht ein Button zur Verfügung, welches ein Kontextmenü öffnet.

![Admin UI](https://github.com/wte4j/wte4j/blob/master/doc/images/wte4j-admin-UI.png)
 
## Aktionen des Kontextmenüs

![Contextmenu](https://github.com/wte4j/wte4j/blob/master/doc/images/wte4j-admin-UI_contextmenu.png)
 
**Download Template:** Mit dieser Funktion kann die aktuelle Vorlage herunter geladen und bearbeitet werden.

**Update Template:** Hier kann eine angepasste Vorlage ausgewählt und gespeichert werden. Wenn die Vorlage durch einen anderen Benutzer gesperrt ist, ist dies nicht möglich.

**Lock Tempalte:** Sperrt ein Dokument für andere Benutzer.

**Unlock Tempalte:** Gibt ein gesperrtes Dokument wieder frei.

**Delete Template:** Löscht eine Vorlage nach Bestätigung.

# Userguide für Entwickler

## Verwendung der API

### Zugriff auf wte4j

Zugriff auf die Funktionen der Engine erfolgt über das Interface ch.born.wte.TemplateEngine. Da die Engine eine normale Spring-Bean mit der ID „wordTemplateEngine“ ist, erfolgt der Zugriff auf die Engine über die in Spring üblichen Arten:

Injection:

    @Autowired
    private TemplateEngine wte4j;

Via Spring-Applicationcontext:

    TemplateEngine wte4j=context.getBean(TemplateEngine.class);

### Erstellen einer Vorlage

    TemplateBuilder<Foo> builder = wte4j.getTemplateBuilder(Foo.class);
    Template<Integer> template = builder.setDocumentName(documentName)
    		.setLanguage(language)
    		.setAuthor(new User(userId,displayName))
    		.build();

### Speichern einer Vorlage

    Template<Foo> template = ....
    ....
    TemplateRepository repository = wte4j.getTemplateRepository();
    template = repository.persist(template);

### Generieren von Dokumenten aus einer Vorlage

    Foo data = ....
    String templateName = "foo"
    String language= = "de"
    TemplateRepository repository = wte4j.getTemplateRepository();
    Template<Model> template= repository.getTemplate(templateName, 
    		language, Foo.class);
    File generated = new File(“generated.docx”);
    template.toDocument(data, generated);
    //OR
    OutputStream out =...
    Template.toDocument(data, out);
