### Export<br>
Define your **own ExportService implementing Impala\IExportService** and pass it as parameter to export method:<br>
/** @var MyExportService @inject */<br>
&nbsp;&nbsp;&nbsp;&nbsp;public $exportService;<br>
public **actionDefault**($value) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;$this->grid->table('table')<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->export($exportService);<br>
}<br>
or pass boolean to use default Impala\ExportService:<br>
public **actionDefault**($value) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;$this->grid->table('table')<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->export(true);<br>
}<br>
to exclude column from export use @hidden,@unrender or @unexport annotation in [select statment](https://github.com/landrisek/Impala/wiki/Select-statement):<br>
->select(['column' => 'table.column@unexport'])<br>
### Import<br>
Define your **own ImportService implementing Impala\IImportService** and pass it as parameter to export method:<br>
/** @var MyImportService @inject */<br>
&nbsp;&nbsp;&nbsp;&nbsp;public $importService;<br>
public **actionDefault**($value) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;$this->grid->table('table')<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->import($importService);<br>
}<br>
### Files (images, csv)<br>
final class MyImageService implements Impala\IImport {<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function save(array $response): void {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$response['row'][$response['key'] . '_gallery']['Attributes']['data']['_' . $size] = self::ASSETS . $response['file'];<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this->imagesRepository->addImage($response['primary']['Attributes']['value']);<br>
}<br>
final class MyImageService implements Impala\IImport {<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function save(array $response): void {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
file_put_contents(self::ASSETS . $response['_name'], $response['_file']);<br>
}<br>
<br>