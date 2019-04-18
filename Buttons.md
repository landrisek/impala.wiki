**Add Button**<br>
$mymyButton = new MyButtons implements Impala\IButton;<br>
$this->builder->button($myButton);<br>
**IButton::getButtons**<br>
Should return array wiht component values, Impala will run action MyListener:push on given button.<br>
**IButton::push**<br>
Will be run on given button. Return array with keys _rows, pages_ and optional _message_. Key _pages_ hold valid integer of float number which will increase (if positive), decrease (if negative) sum of pages or do nothing (if zero given). If message is given, it will not proceed and return only alert message.<br>
**Examples**<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function getButtons(): array {<br>
&nbsp;&nbsp;&nbsp;&nbsp;return ['submit' => ['className' => 'btn btn-default',<br> 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'label' => $this->translatorModel->translate('approve choice'),<br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'width' => '0']];<br>
}<br>