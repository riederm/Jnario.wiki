## Extend the grammar

    grammar org.jnario.spec.Spec with org.jnario.xbase.richstring.XbaseWithRichstring

### Use the Richstring rule somwhere
By default the XbaseWithRichstrings-grammar adds the Richstring rule to the XStringLiteral-Rule of Xbase
    XStringLiteral returns xbase::XExpression:
	SimpleStringLiteral | RichString;

## Adapt your mwe2
    Workflow {
	...
        bean = StandaloneSetup {
	    ...
	    registerGenModelFile = "platform:/resource/org.jnario.xbase.richstring/model/XbaseRichString.genmodel"
	}


