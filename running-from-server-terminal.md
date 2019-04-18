See [golang example](https://github.com/landrisek/masala/blob/master/examples/MyFacade.go)<br>
In controller:<br>
/** @var IBuilder @inject */<br>
public $grid;<br>
public function actionConsole {<br>
&nbsp;&nbsp;&nbsp;&nbsp;$this->identity = new Identity(86, null, ['settings' => '[]']);<br>
&nbsp;&nbsp;&nbsp;&nbsp;$this->grid = $this->myRepository->getMyBuilder();<br>
}<br>