**IBuilder::edit**<br>
You can enable editing by [boolean value](https://github.com/landrisek/impala/blob/master/services/Builder.php#L322) or by defining your own service implements [impala\IEdit](https://github.com/landrisek/impala/blob/master/interfaces/IEdit.php) interface.<br> 
$this->edit = new IEdit();<br>
$this->grid->edit($this->edit)<br>