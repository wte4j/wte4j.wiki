# Eine neue Vorlage erstellen
Die wte4j erstellt beim Anlegen einer neuen Vorlage basierend auf dem definierten Datenmodell eine Basisvorlage. Am einfachsten ist es diese Vorlage als Ausgangspunkt zu verwenden, denn in der Basisvorlage sind bereits alle Platzhalter für dynamische Inhalte angelegt. Die wte4j unterstützt nur die XML-Varianten der Word-Formate ab MS Office 2007.

# Eine Vorlage bearbeiten
## Platzhalter für Inhalte
Ein Platzhalter für einzufügenden Inhalt, wird in einer Vorlage über ein Content-Control Element definiert. Content-Controls stehen ab Office 2007 zur Verfügung. Entsprechend können Vorlagen mit einem Word ab Office 2007 editiert werden. Hier ein Beispiel:

![content-control](https://github.com/wte4j/wte4j/blob/master/doc/images/content-control.png)
 
Damit in Word eigene Platzhalter erstellt werden können, muss das Menü Entwicklertools freigeschaltet werden. Dieses Menü kann unter Datei > Optionen > Menüband anpassen in Word freigeschaltet werden.
Aktuell unterstützt die wte4j Plain-Text Content-Controls. Die Content-Controls dürfen im Hauptbereich als auch in den Kopf- oder Fusszeilen vorkommen. Sie können beliebig kopiert und an anderen Stellen in der Vorlage eingefügt werden.
Der Inhalt wird über die Properties eines Content-Controls definiert:

![content-control properties](https://github.com/wte4j/wte4j/blob/master/doc/images/content-control-properties.png)
 
## Formatierung
Durch eine format: Anweisung kann die Darstellung des eingefügten Inhalts verändert werden:

### Formatierung von Zahlen
Zahlen in Templates können wie folgt formatiert werden:
format:number([fractionDigits, Zahl)])
format:number([fractionDigits, Zahl],[groupThousends,{true/false}])
Mit fractionDigits wird die Anzahl Kommastellen definiert und mit groupThousends kann die Anzeige von 1000er-Gruppierung definiert werden.

### Formatierung von Datums- und Zeitangaben
Folgende vordefinierten Formatierungen stehen zur Verfügung:
format:date([style, {short, medium, long}]) 
format:time([style, {short, medium, long}])
format:dateTime([dateStyle, (short, medium, long)], dateStyle, (short, medium, long)])
short, medium, long sind vordefinierter Datums und Zeitformate:
Weiter können Datum- und Zeitwerte mit einem festen Pattern formatiert werden. (Siehe java.text.SimpleDateFormat):
format:customDateTime([pattern])
format:number(fractionDigits, groupThousends)

### Textformatierungen
Content Controls können mit Textformatierungen wie fett, kursiv, Farbe usw. versehen werden wie normaler Text in einem Word-Dokument. Diese Formatierungen werden bei der Dokumentengenerierung übernommen.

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
