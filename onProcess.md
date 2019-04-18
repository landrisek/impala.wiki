**Lengthy process**<br>
$process = new MyGraph implements Impala\IProcess;<br>
$this->builder->process($process);<br>
IProcess interface has 3 base method: prepare, run and done.<br>
**IProcess::prepare**<br>
To stop processing:<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function done(array $data, IImpalaFactory $impala): array {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$response['Message'] = $this->translatorReposiotry->translate('First do some other action.');<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
**IProcess::done**<br>
Done method return array with optional values which can overwrite attributes or properties of div which will be displayed after lengthy process is finished, like its label, href or message for standard bootstrap div message. If optional key redirect if filled, grid will be redirected to given destination<br>
**Examples**<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function done(array $data, IImpalaFactory $impala): array {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return ['label' => $this->translatorRepository->translate('Lengthy process has been finished.')];<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function done(array $data, IImpalaFactory $impala): array {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return ['label' => $this->translatorRepository->translate('Please wait. You are being redirected.'),<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'redirect' => $this->linkGenerator->link($impala->presenter->getName() . ':action', $parameters);<br> 
&nbsp;&nbsp;&nbsp;&nbsp;}<br>            