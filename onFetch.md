**IBuilder::fetch**<br>
You can modify final data including styles with callback. In callback is passed IBuilder and row data in array format. No other data is allowed. It is considered for best practice to type callback parameters for future DI implementation in Impala<br>
**IRow**<br>
Impala\IRow overload all fetched columns as public properties, so it can be uses as ActiveRow. E.g., call $this->row->id would return id value of given row. To detect conflict of this public overloaded properties and private overload properties, there is InvalidStateException called also by automatic tests if conflict occured. All private properties of IRowBuilder begin on "row" (rowData, etc.) to avoid conflict. As long as you keep code standard to not using big letters in your name columns, you should be fine. However it means you should not have columns in your tables with same name as any private IRow stated   [here](https://github.com/landrisek/Impala/blob/master/services/Row.php). It is price for starightforward calling of columns from IRow<br> 
**Mock filter by NULL in select statement**<br>
In case you need independent filter process in Impala\IFetch:<br>
$this->grid->table('table')->select('alias'=>null)<br>
**Mock data**<br>
$fetch = new MyFetch implements Impala\IFetch;<br>
$this->builder->fetch($fetch);<br>
**IFetch::fetch**<br>
<br>
public class MyFetch implements Impala\IFetch {<br>
<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function fetch(IBuilder $builder): array {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$offset = ($builder->getPost('offset') - 1) * $this->pagination;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$now = strtotime('-' . $offset . ' month');<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$date = strtotime('-' . $this->pagination . ' month', $now);<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$months = [];<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;while($date < $now) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$months[] = ['date' => date('M Y', $date)];<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$date = strtotime('+1 month', $date)
;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return $months<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function sum(IBuilder $builder): int {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$date = strtotime(self::DATE);<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$now = strtotime('now');<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$sum = 1;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;while($date < $now) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$sum++;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$date = strtotime('+1 month', $date);<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
}<br>



