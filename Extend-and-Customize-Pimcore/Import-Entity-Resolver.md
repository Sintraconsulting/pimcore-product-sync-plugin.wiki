As we can see in [Documentation](https://pimcore.com/docs/5.x/User_Documentation/DataObjects/CSV_Import/Resolver/index.html), in CSV Import we can use different kinds of resolver strategies in order to determine if an object already exists and must bu updated or if is a new one.

In addition to the standard methods, Pimcore offer the possibility to define a custom PHP resolver.
In order to implement a custom resolver, just create a PHP class that extends the Pimcore **AbstractResolver** class.
In the CSV Import interface select "**Code**" as Resolver Type and pass your custom resolver class path.

In the following example, we will see a simple operator that parse a column text and decode html entities (e.g. the string "&ltbr&gt" is trasformed in "\<br\>").

We use the additional data to let Pimcore know in which object field the formatted value must be set.
Let's say that we want to use our custom operator for the "description" field; the additional data passed to the operator will be a simple json string like:

``` json
{"field": "description"}
```

Using PHP reflection, we are able to properly set the parsed field.

``` php
namespace SintraPimcoreBundle\Import\Operators;

use Pimcore\DataObject\Import\ColumnConfig\Operator\AbstractOperator;
/**
 * Escape HTML tags 
 */
abstract class HTMLOperator extends AbstractOperator{
    
    private $additionalData;
    
    public function __construct(\stdClass $config, $context = null)
    {
        parent::__construct($config, $context);

        $this->additionalData = json_decode($config->additionalData,true);
    }
    
    /**
     * Dynamically invoke field setter for html fields 
     */
    public function process($element, &$target, array &$rowData, $colIndex, array &$context = array()) {  
        
        $text = $rowData[$colIndex];
        $field = $this->additionalData["field"];
        
        $reflection = new \ReflectionObject($target);
        $setFieldMethod = $reflection->getMethod('set'. ucfirst($field));
        $setFieldMethod->invoke($target, $this->escapeHTML($text));

    }
    
    public function escapeHTML($text){
        return html_entity_decode($text);
    }

}
```
**N.B**
In object creation you MUST set the "key" field value. Key is used to define object Path and is the visible name of the object in the Pimcore interface. **Not defining key in import resolver will lead to an error**.