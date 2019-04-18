You can create your own react form using all advantage of validators and asynchronous javascript rerendering only for specific component by extending [ReactForm](https://github.com/landrisek/Impala/blob/master/components/ReactForm.php): <br>
## With your own react component:<br>
final class MyForm extends Impala\ReactForm {<br>
public function __construct(string $assets, \Impala\IBuilder $builder, \Nette\Http\IRequest $request) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;parent::__construct($myAssets . '/MyForm.js', null, $request);<br>
&nbsp;&nbsp;&nbsp;&nbsp;$this->builder = $builder;<br>
}<br>
or:<br>
public function __construct(string $assets, Nette\Http\IRequest $request) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;parent::__construct($myAssets . '/MyForm.js', 'myId', $request);<br>
}<br>
## Without your own react component (only php):<br>
final class MyForm extends Impala\ReactForm {<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function __construct(string $assets, \Nette\Http\IRequest $request, \Nette\Localization\ITranslator $translatorRepository) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;parent::__construct($impalaAssets . '/GeneralForm.js', 'generalForm', $request);<br>
&nbsp;&nbsp;&nbsp;&nbsp;$this->translatorRepository = $translatorRepository;<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function attached(\Nette\ComponentModel\IComponent $presenter): void {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;parent::attached($presenter);
&nbsp;&nbsp;&nbsp;&nbsp;if ($presenter instanceof \Nette\Application\IPresenter) {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this->addText('email', ucfirst($this->translationsRepository->translate('email')))->addRule(\Impala\Validators::EMAIL);<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
## Overriding validation and submit methods:<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function handleValidate(): void {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$values = $this->builder->getPost('row');<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$validators = [];<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if(!is_string($values['myString'])) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$validators['myKey'] = self::NOT_STRING;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this->getPresenter()->sendResponse(\Nette\Applications\Responses\JsonResponse($validators));<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function handleSubmit(): void {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$values = $this->builder->getPost('row');<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
## Google map:<br>
$this->addGoogleMap('gps', 'Gps', ['data' => ['Latitude' => $row['latitude'], 'Longitude' => $row['longitude'], 'Zoom' => 11]]);<br>
## ReactForm:<br>
In php you need your nette component to extend Impala\ReactForm<br>
In react you need your react component to extend file in [Form.jsx on github](https://github.com/landrisek/Impala/blob/master/react/Form.jsx)<br>
$form = new ReactForm();<br>
$form->addProgressBar('submitId');<br>
$form->addSubmit('submitId','onClick'=>'start');<br>
Added progressbar would be bind to Impala:handlePrepare(), Impala:handleRun(), Impala:handleDone() or running this.run(data, progressBarId) method in Form.jsx can be overloaded in react child component<br>
## Ordering**<br>
As Impala\ReactForm need to concat keys with numerics values with underscore (e.g. "_6"), Impala\IRowBuilder must treat this in update methods. This is provide in automatic test RowBuilder.phpt and depend on setting primary keys for testUser in config:<br>
