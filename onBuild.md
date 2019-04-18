**IBuilder::build**<br>
You can replace value in rows with defining your own service implements Impala\IBuild interface.<br> 
$this->build = new IBuild();<br>
$this->grid->select(['column'=>'column','alternate'=>'alternate@hidden')<br>
&nbsp;&nbsp;&nbsp;&nbsp;->build($this->build)<br>
**Style rows:**<br>
IBuild::build(array $row) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;if(...) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$row['style'] = ['color'=>'red']; <br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;return $row;<br> 
}<br>
**Style cell:**<br> 
IBuil::build(array $row) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;$row['column']['Attributes']['style'] = ['color'=>'red']; <br>
&nbsp;&nbsp;&nbsp;&nbsp;return $row;<br> 
}<br>
**Html in cell:**<br> 
IBuild::build(array $row) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;$row['column'] = ['Attributes' => ['href' => 'myUrl/?id=' . $row['id']],<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'Label' => $row['column'],<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'Tag' => 'a'];<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;return $row;<br> 
}<br>
**Checkbox:**<br>
if(1 == $row['submit']) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;$row['submit'] = ['Attributes' => ['checked' => 'checked', 'value' => 1, 'type' => 'checkbox'],'Tag' => 'input'];<br>
} else if(0 == $row['submit']) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;$row['submit'] = ['Attributes' => ['value' => 0, 'type' => 'checkbox'],'Tag' => 'input'];<br>
}<br>
**Datetime:**<br>
$row['date'] = ['Attributes' => ['className' => 'form-control', 'format' => 'd.m.Y', 'type' => 'text', 'value' => $row['date']], 'Method' => 'addDateRow'];
**Mock filter by NULL in select statement**<br>
In case you need independent filter process in Impala\IFetch:<br>
$this->grid->table('table')
&nbsp;&nbsp;&nbsp;&nbsp;->select('alias'=>null)<br>
&nbsp;&nbsp;&nbsp;&nbsp;->select('alias'=>'@annotation')<br>