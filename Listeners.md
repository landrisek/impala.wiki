**Add listener**<br>
$myListener = new MyListener implements Impala\IListener;<br>
$this->builder->listen($myListener);<br>
**IListener::getKeys**<br>
Should return array wiht integer values, Impala will run action MyListener:listen on given keycode (e.g. 13 for Enter).<br>
**IListener::listen**<br>
Will be run on given keycode<br>
**Examples**<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function getKeys(): array {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return [13];<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>