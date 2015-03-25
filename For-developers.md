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
