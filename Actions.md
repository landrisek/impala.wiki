### Custom action method<br>
Use [build statement](https://github.com/landrisek/impala/wiki/Build-statement) and overload __actions_ key to create custom action methods:<br>
final class MyBuild implements IBuild {<br>
&nbsp;&nbsp;&nbsp;&nbsp;private $linkGenerator;<br>
&nbsp;&nbsp;&nbsp;&nbsp;private $translatorRepository;<br>
public function __construct(Nette\Application\LinkGenerator $linkGenerator, Nette\Localization\ITranslator $translatorRepository) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;$this->linkGenerator = $linkGenerator;<br>
&nbsp;&nbsp;&nbsp;&nbsp;$this->translatorRepository = $translatorRepository;<br>
}<br>
public function build(array $row): array {<br>
&nbsp;&nbsp;&nbsp;&nbsp;$row['_actions'] = ['variants' => ['Attributes' => ['className' => 'fa-hover fa fa-edit',<br>
&nbsp;&nbsp;&nbsp;&nbsp;'href' => $this->linkGenerator->link('Default:Default:edit', [$row['id']]),<br>
&nbsp;&nbsp;&nbsp;&nbsp;'title' => $this->translatorRepository->translate('edit'),<br>
&nbsp;&nbsp;&nbsp;&nbsp;'target' => '_blank'],<br>
&nbsp;&nbsp;&nbsp;&nbsp;'Label' => '',<br>
&nbsp;&nbsp;&nbsp;&nbsp;'Tag' => 'a']];<br>
&nbsp;&nbsp;&nbsp;&nbsp;return $row;<br>
}<br>
### Enable default edit action method in controller<br>
$this->grid->edit(new [Impala\IEdit](https://github.com/landrisek/impala/blob/master/interfaces/IEdit.php));<br>
or:<br>
$this->grid->edit(true);<br>
### Enable default delete action method in controller<br>
$this->grid->remove(new [Impala\IRemove](https://github.com/landrisek/impala/blob/master/interfaces/IRemove.php));<br>
### Enable default image delete action method in controller<br>
After adding [addGallery statement](https://github.com/landrisek/impala/blob/master/react/Form.jsx) in ReactForm  and adding $this->grid->edit(new Impala\IEdit); you can implement:<br>
public function delete(array $image, array $row): array {<br>
&nbsp;&nbsp;&nbsp;&nbsp;unlink($this->images . '/' . $image['keyOfYourGalleryComponent'] . '/' . $image['photo'] . self::SUFFIX);<br>
&nbsp;&nbsp;&nbsp;&nbsp;$this->imagesRepository->delete($row['id']['Attributes']['value']);<br>
&nbsp;&nbsp;&nbsp;&nbsp;return $row;<br>
}<br>
$this->grid->remove(new [Impala\IRemove](https://github.com/landrisek/impala/blob/master/interfaces/IRemove.php));<br>
### Enable default insert action method in controller<br>
$this->grid->insert(new [Impala\IAdd](https://github.com/landrisek/impala/blob/master/interfaces/IAdd.php));<br>