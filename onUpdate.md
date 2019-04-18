**IBuilder::update**<br>
Update method use one argument as callback.<br>
**Mock filter by NULL in select statement**<br>
In case you need independent filter process in Impala\IFetch:<br>
$this->grid->table('table')
&nbsp;&nbsp;&nbsp;&nbsp;->select('alias'=>null)<br>
&nbsp;&nbsp;&nbsp;&nbsp;->select('alias'=>'@annotation')<br>
**Exceptions**<br>
**More checkboxes in one row**<br>
Can be treated in Impala\IUpdate like this:<br>
/** @return array */<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function update(string $key, array $row): IBuilder {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if(false != $row[$key]['Attributes']['checked']) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this->myModel->update($row[$key], [$key => 0]);<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$row[$row['_key']]['Attributes']['checked'] = false;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;} else {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this->myModel->update($row[$key], [$key => 1]);<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$row[$key]['Attributes']['checked'] = 'checked';<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return $row;<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>