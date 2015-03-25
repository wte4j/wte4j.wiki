# Usage of the API

## Access wte4j
To access to the wte4j operations take place over the interface `ch.born.wte.TemplateEngine`. You can easy use the wte4j as a simple Spring-Bean with the ID „wordTemplateEngine“. The binding is done with Spring:

Injection:

    @Autowired
    private TemplateEngine wte4j;

Spring-Applicationcontext:

    TemplateEngine wte4j=context.getBean(TemplateEngine.class);

## Create a template

    TemplateBuilder<Foo> builder = wte4j.getTemplateBuilder(Foo.class);
    Template<Integer> template = builder.setDocumentName(documentName)
    		.setLanguage(language)
    		.setAuthor(new User(userId,displayName))
    		.build();

## Save a template

    Template<Foo> template = ....
    ....
    TemplateRepository repository = wte4j.getTemplateRepository();
    template = repository.persist(template);

## Generate documents based on a template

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
