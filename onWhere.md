**IBuilder::where**<br>
First argument of where method is can be name of column alias defined in select statement and second (optional) is its value:
$this->grid->where('column', 'value')<br>
$this->grid->where('column !=', 'value')<br>
$this->grid->where('column >', 'value')<br>
First argument of where method can be WHERE query.:<br>
$this->grid->where('column > 10')<br>
Third (optional) argument can be bool or callback which decide if given where statement would be used at all:<br>
$this->grid->where('column', 'value', !empty($value) }
$this->grid->where('column', 'value', function($value) { return is_numeric($value) }
**IBuilder::filter**<br>
Note that callbacks modify rows **after** fetching data, so filter and sorting does not apply to this data. You have to define callback for filtering with method IBuilder::onFilter. Or you can use @unfilter for these cases. You can also achieve similar results to use modification inside SQL query.<br>
E.g.<br>
$callback = function (IBuilder $builder, array $row) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$from = new DateTime($builder->getFilter($this->transactions . '.date >='));<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$to = new DateTime($builder->getFilter($this->transactions. '.date <='));<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$row['average'] = round($row['sold'] / $from->diff($to)->format('%a'), 2);<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return $row;<br>
&nbsp;&nbsp;&nbsp;&nbsp;};<br>
can be replaced by:<br>
`date` AS table.date, SUM(fc_transactions.amount) / (SELECT DISTINC(FORMAT_DATE(table.date, "Y.m.d.") WHERE date >= `date`)<br>
However, latter mentioned would have more expensive performance. If you overwrite string value in row to array, its values will be used as properties in react component including onChange, onClick, etc. values.<br>
->onBuild('column', function(IBuilder $builder, array $row) { $row['column'] = ['value' => $row['column'], 'tag'=>'input',Attributes'=>['type' => 'text']]; return $row; })<br>
**Date formating**<br>
In config.neon:<br>
**parameters:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;format: Y-m-d<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;date:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;edit: Y-m-d<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;select: GET_FORMAT(DATE,"EUR")<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;query: Y-m-d<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;text: d.m.Y<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;time:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;edit: 'Y-m-d H:i:s'<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;select: GET_FORMAT(DATE,"EUR")<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;query: Y-m-d<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;text: 'd.m.Y H:i:s'<br>
Edit formats are used in EditForm, select in filter SelectBox, query in database queries and text in filter input text.<br>
**Url default parameters**<br>
To run default filtering:<br>
<a href={plink 'Presenter:action', 'impala-spice'=>'{"column":["key"]}'} ><br>
<a href={plink 'Presenter:action', 'impala-spice'=>'{"column":["_1"]}'} ><br>