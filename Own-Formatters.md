A Formatter converts Java objects into text. If there is no a Formatter defined for an object the `toString()` method is called. Wte4j has already Formatters defined for numbers, dates and time values. Furthermore the wte4j offers the possibility to add your own Formatters. An example you can find below:

    1.	@FormatterName("currency")
    2.	@DefaultFormatter({ java.lang.Long.class })
    3.	public class CurrencyFormatter implements Formatter {
    4.	public CurrencyFormatter() {
    5.	.....
    6.	}
    7.	public CurrencyFormatter(String currency) {
    8.	......
    9.	}
    
    10.	public String format(Object o) {
    11.	.......
    12.	}
    13.	}


<table>
<tr>
 <th>Line</th>
 <th>Description</th>
</tr>
<tr>
 <td>1</td>
 <td>The annotation @FormatterName defines the name of the Formatters. In a template you can use the Formatter with that name (e.g. format:currency)</td>
</tr>
<tr>
 <td>2</td>
 <td>@DefaultFormatter defines the Formatter the default. This Formatter will be used if a content-control has no Formatter set. This annotation is optional. A Formatter doesn't have to be defined as a default-Formatter.</td>
</tr>
<tr>
 <td>4</td>
 <td>A Formatter annotated with @DefaultFormatter must have a default-Constructor.</td>
</tr>
<tr>
 <td>7</td>
 <td>If a Formatter supports the use of parameter you have to implement a corresponding constructor. In the template the call `format:long(Fr)` results in a call of the consturctor with a String as a parameter. Strings, Enumerations, Integers and Booleans are supported as parameter values.</td>
</tr>
<tr>
 <td>10</td>
 <td>The method format() is called by the wte4j to transform an object into text. The Formatter has to be registerd in the FormatterRegistry by calling the registerClass(formatterClass) method before using in a template. The FormatterRegistry is a Spring-Bean.</td>
</tr>
</table>
	