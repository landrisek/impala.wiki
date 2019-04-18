**Add graph**<br>
$graph = new MyGraph implements Impala\IGraph;<br>
$this->builder->graph($graph);<br>
**IChart::chart**<br>
<br>
public class MyChart implements Impala\IChart {<br>
<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function chart(array $spice, array $row): array {<br>
&nbsp;&nbsp;&nbsp;&nbsp;$date = date('Y-m-d', strtotime($row['date']));<br>
&nbsp;&nbsp;&nbsp;&nbsp;$last = date('Y-m-d', strtotime("+1 month", strtotime($row['date'])));<br>
&nbsp;&nbsp;&nbsp;&nbsp;$orders = [];<br>
&nbsp;&nbsp;&nbsp;&nbsp;$prices = [];<br>
&nbsp;&nbsp;&nbsp;&nbsp;while($date < $last) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$orders[] = ['x' => intval(date('d', strtotime($date))), 'y' => $this->myModel->getOrders($date)];<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$prices[] = ['x' => intval(date('d', strtotime($date))), 'y' => $this->myModel->getPrices($date)];<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$date =  date('Y-m-d', strtotime("+1 day", strtotime($date)));<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
<br>
&nbsp;&nbsp;&nbsp;&nbsp;return [$orders, $prices];<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
}<br>
<br>
**More info about npm implementation**<br>
Impala is using library [eact-easy-chart](https://rma-consulting.github.io/react-easy-chart/)<br>