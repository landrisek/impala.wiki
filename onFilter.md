## IFilter::filter
You can replace options in select input of FilterForm by defining your own service implements Impala\IFilter interface.<br>
final class MyFilter implements [\Impala\IFilter](https://github.com/landrisek/Impala/blob/master/interfaces/IFilter.php)  {<br>
&nbsp;&nbsp;&nbsp;&nbsp;...<br>
}<br>
$filter = new MyFilter(); <br>
$this->grid->filter($this->filter);<br>