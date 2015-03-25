Formatter übernehmen die Konvertierung von Java-Objekten zu Text. Wenn für ein Objekt kein Formatter definiert ist, wird die Methode toString() verwendet.
Die wte4j bietet bereits Formatter für Zahlen, Datum und Zeitwerten. Und bietet die Möglichkeit neue Formatter zu erstellen. Hier ein Bsp.:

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
 <td>Die Annotation @FormatterName definiert den Namen des Formatters. Im Template steht der Formatter unter diesem Namen zur Verfügung: format:currency referenziert werden.</td>
</tr>
<tr>
 <td>2</td>
 <td>@DefaultFormatter definiert den Formatter als Standard für einen gegebenen Typ. Dieser Formatter wird genommen, wenn in einem Content-Control kein Formatter definiert wird. Diese Annotation ist optional. Ein Formatter muss nicht als Default-Formatter definiert werden.</td>
</tr>
<tr>
 <td>4</td>
 <td>Ein Formatter annotiert mit @DefaultFormatter muss ein Default-Constructor haben.</td>
</tr>
<tr>
 <td>7</td>
 <td>Soll ein Formatter in einer Vorlage mit Parameter konfiguriert werden können, muss ein passender Constructor existieren. Im Template führt format:long(Fr) zum Aufruf von diesem Consturctor Strings, Enumerationen, Zahlen und Booleans werden als Parameter unterstützt.</td>
</tr>
<tr>
 <td>10</td>
 <td>Diese Methode wird von der Engine aufgerufen um ein Objekt in Text umzuwandeln.
Der Formatter muss in der FormatterRegistry mit registerClass(formatterClass) registriert werden, bevor er in den Vorlagen verwendet werden kann. FormatterRegistry ist eine Spring-Bean.
</td>
</tr>
</table>
	