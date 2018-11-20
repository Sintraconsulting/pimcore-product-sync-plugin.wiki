As we can see in the [Documentation](https://pimcore.com/docs/5.x/User_Documentation/DataObjects/CSV_Import/Operators/PHPCode.html), in CSV Import, value contained in a simple cell may be imported in a complex way.
Pimcore allow to manage cell values in order to properly import all kind of fields.

In order to implement a custom field operator, just create a PHP class that extends the Pimcore AbstractOperator class.

Let's see an example skeleton:

``` php
class MyOperator extends AbstractOperator{
    
    public function process($element, &$target, array &$rowData, $colIndex, array &$context = array()) {
        //Implementation here
    }

}
```
