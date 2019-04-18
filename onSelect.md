### Explanations<br>
**Annotations are used within array of columns passed as argument in $this->grid->select($columns) method OR as comment in MySQL columns:**<br>
Key of array is alias use in SQL as "...FROM table.column AS `alias`..."<br>
and also as first argument for \Nette\Localization\Itranslator::translate method<br>
$this->grid->table('table')<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->select('alias'=>'table.column@annotation')<br>
### Mock column for IBuild, IUpdate, IFilter:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->select('alias'=>'@annotation')<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->select('alias'=>null)<br>
### Annotations in filtering through IBuilder::select<br>
@Api:Demo (not show column in all actions of ApiModule\DemoPresenter)<br>
@Api:Demo:default (not show column in default action of ApiModule\DemoPresenter)<br>
@addMultiSelect (create multiselect from table column)<br>
@addDate (add datepicker as filter)<br>
@addDateTime (add datetimepicker as filter)<br>
@addCheckbox (add checkbox as filter)<br>
@addRange (add date range as filter)<br>
@addSelect (add selectbox as filter)<br>
@addText (add text input as filter)<br>
@atrributes{"class":"form-control datetimepicker"} (attributes of filter in VALID json)<br>
@disable (render but disable column)<br>
@email (email validator)<br>
@fetch (set first available default value in FilterForm)<br>
@hidden (does not render nor select column from table)<br>
@onchange (->setAttribute("onchange", "submit()")<br>
@required (->isRequired)<br>
@style{"float":"left"} (style for filter input in VALID json)<br>
@summary (final summary for given column by SUM statement without offset limitation)<br>
@unedit (does not render column in IRowFormFactory)<br>
@unfilter (does not render filter for given column)<br>
@unrender (select column for filtering and where clause but not render in grid)<br>
@unexport (exclude from export if enabled with [export method](https://github.com/landrisek/Impala/wiki/Imports-and-export))<br>
@upload (->addUpload)<br>
@where{"anotherColumn":"default value"} (trigger additional clause in case of filtering given column)<br>
@textarea (->addTextArea)<br>
