When dealing with entities, we may be interested in the events that concern them. For example, we might want to set up a custom parameter before saving or display the value of a field after saving the entity. In order to do that, we can use Event Listener.

First of all, we need to define which event we want to listen to, creating an _eventlistener.yml_ file:

``` yml
services:
    
    SintraPimcoreBundle\EventListener\SintraPimcoreObjectListener:
        tags:
            - { name: kernel.event_listener, event: pimcore.dataobject.preAdd, method: onPreAdd }
            - { name: kernel.event_listener, event: pimcore.dataobject.preUpdate, method: onPreUpdate }
            - { name: kernel.event_listener, event: pimcore.dataobject.postUpdate, method: onPostUpdate }
            - { name: kernel.event_listener, event: pimcore.dataobject.postDelete, method: onPostDelete }
```

Subsequently, add that file to Extension file for Dependency Injection.

``` php
class SintraPimcoreExtension extends Extension
{
    public function load(array $configs, ContainerBuilder $container)
    {
        [...]
        
        $loader->load('eventlistener.yml');
    }
}
```

On the **SintraPimcoreBundle** we have chosen to develop a general object event listener and invoke specific custom function for each concrete class of objects instead of create an event listener for each class.
Let's see a complete example of Event Listener. 

``` php
namespace SintraPimcoreBundle\EventListener;

use Pimcore\Event\Model\DataObjectEvent;
use SintraPimcoreBundle\EventListener\AbstractObjectListener;

class SintraPimcoreObjectListener {
    
    [...]
    
    public function onPreUpdate (DataObjectEvent $e) {
       AbstractObjectListener::onPreUpdate($e);
    }
    
    [...]
}
```

In this main class we just listen for the events, and then we pass it to an abstract listener. This class provide an abstract dispatcher method that needs to be implemented in order to invoke the event listener action to each class.
The _ObjectListener_ class will implement this function.

``` php
namespace SintraPimcoreBundle\EventListener;

use Pimcore\Event\Model\DataObjectEvent;
use Pimcore\Logger;
use Pimcore\Model\DataObject\Concrete;
use SintraPimcoreBundle\EventListener\General\ObjectListener;
use SintraPimcoreBundle\Resources\Ecommerce\BaseEcommerceConfig;

use ReflectionClass;

abstract class AbstractObjectListener {
    
    /**
     * @param Concrete $dataObject
     */
    public abstract function preUpdateDispatcher($dataObject);

    public static function onPreUpdate (DataObjectEvent $e) {
       
        if ($e instanceof DataObjectEvent) {
            $obj = $e->getObject();
            
            $objectListener = new ObjectListener();
            $objectListener->preUpdateDispatcher($obj);
            
            $customizationInfo = BaseEcommerceConfig::getCustomizationInfo();
            $namespace = $customizationInfo["namespace"];
            
            if($namespace != null && !empty($namespace)){
                Logger::info("AbstractObjectListener - Custom onPreUpdate Event for namespace: ".$namespace);
                $customObjectListenerClassName = '\\'.$namespace.'\\SintraPimcoreBundle\\EventListener\\ObjectListener';
                
                if(class_exists($customObjectListenerClassName)){
                    $customObjectListenerClass = new ReflectionClass($customObjectListenerClassName);
                    $customObjectListener = $customObjectListenerClass->newInstance();
                    $customObjectListener->preUpdateDispatcher($obj);
                }else{
                    Logger::warn("AbstractObjectListener - WARNING. Class not found: ".$customObjectListenerClass);
                }
            }
        }
    }
    
    [...]

}
```
This abstract listener invoke the **SintraPimcoreBundle** generic _ObjectListener_ and then check the existence of a custom 
_ObjectListener_ in "CustomBundle" eventually defined in the _BaseEcommerceConfig_ class during the [SintraPimcoreBundle installation](/How-to-Install-SintraPimcoreBundle). 
Check [How to Customize SintraPimcoreBundle](/How-to-Install-SintraPimcoreBundle/How-to-Customize-SintraPimcoreBundle) for more details.

``` php
namespace SintraPimcoreBundle\EventListener\General;

use Pimcore\Model\DataObject\Concrete;
use SintraPimcoreBundle\EventListener\AbstractObjectListener;

/**
 * Implementation of ObjectListener
 */
class ObjectListener extends AbstractObjectListener{

    [...]

    /**
     * Dispatch the preUpdate event to the specific class listener
     * If the object class is not managed for the preUpdate event, do nothing
     * For folder data objects the classname is null
     *
     * @param Concrete $dataObject the object to update
     */
    public function preUpdateDispatcher($dataObject) {
        if ($dataObject instanceof Concrete) {
            $className = strtolower($dataObject->getClassName());
        } else {
            $className = strtolower($dataObject->o_className);
        }

        switch ($className) {

            case null:
            case "targetserver":
                break;

            default:
                $productListener = new CommonListener();
                $productListener->preUpdateAction($dataObject);
                break;
        }
    }

    [...]
}
```

In this class, the object class is checked. In this example, all classes are directed to a _CommonListener_, but potentially it's possible to create a different listener for each class.

``` php

namespace SintraPimcoreBundle\EventListener;

use Pimcore\Model\DataObject\Concrete;

interface InterfaceListener {
    [...]
    
    /**
     * @param Concrete $dataObject
     */
    public function preUpdateAction($dataObject);
    
    [...]
}

```
``` php

namespace SintraPimcoreBundle\EventListener\General;

use Pimcore\Model\DataObject\Concrete;
use SintraPimcoreBundle\EventListener\InterfaceListener;

class CommonListener extends ObjectListener implements InterfaceListener {

    [...]

    /**
     * Implementation of preUpdate event.
     * 
     * @param Concrete $dataObject the object to update
     */
    public function preUpdateAction($dataObject) {
        //Concrete implementation of the Pre Update Event
    }

    [...]

}

```

The _InterfaceListener_ that provide methods for each event to listen. The _CommonListener_ class implement the interface and provide the concrete action that runs when the event is listened.
If you want to create a new listener for a specific class, you must extend the _ObjectListener_ class and implement the _InterfaceListener_ interface