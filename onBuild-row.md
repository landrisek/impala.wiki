### Statup controller method<br>
&nbsp;&nbsp;&nbsp;&nbsp;/** @var IBuilder */<br>
&nbsp;&nbsp;&nbsp;&nbsp;public $row;<br>
<br>
&nbsp;&nbsp;&nbsp;&nbsp;/** @var IBuilder @inject */<br>
&nbsp;&nbsp;&nbsp;&nbsp;public $grid;<br>
&nbsp;&nbsp;&nbsp;&nbsp;$this->row = $this->grid->copy();<br>
### Action controller method<br>
&nbsp;&nbsp;&nbsp;&nbsp;$this->row->table('myTable')->where('column', $value);<br>
### Create component method<br>
&nbsp;&nbsp;&nbsp;&nbsp;protected function createComponentImpala(): IImpalaFactory {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return $this->ImpalaFactory->create()<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->setGrid($this->grid)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->setRow($this->row);<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
### IEdit::move<br>
Is run after drag and drop action on images created by [Impala\ReactForm::addGallery](https://github.com/landrisek/Impala/blob/master/components/ReactForm.php) in [children components](https://github.com/landrisek/Impala/tree/master/components). As parameters are provided $row with all data of row and image with key of given gallery component, from and to position.
### IEdit::delete<br>
Is run after clicking and submiting delete action created by [Impala\ReactForm::addGallery](https://github.com/landrisek/Impala/blob/master/components/ReactForm.php). As parameters are provided $row with all data of row and image with key of given gallery component and number / key of photo within gallery.