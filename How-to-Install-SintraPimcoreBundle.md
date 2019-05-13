# How to Install SintraPimcoreBundle

Once you have [Installed Pimcore](Pimcore-Installation-Best-Practices), add the following dependencies to your Pimcore _composer.json_ file 
``` json
"require": {
     "...": "...",
     "phpclassic/php-shopify": "v1.0.2",
     "springimport/swagger-magento2-client": "*@dev"
},
```
In order to properly install the **SintraPimcoreBundle**, follow these steps. The execution order is crucial to get a correct installation.

1. Clone the repository in the _src/SintraPimcoreBundle_ directory in yours Pimcore installation

1. Bulk import the configuration file that you will find inside the _Exports/_ folder in order to create Classes, FieldCollections and ObjectBricks needed  by the **SintraPimcoreBundle**.<br>
_1.1. Pimcore < v5.6.0 ----> structure_configuration.json
_1.1. Pimcore >= v5.6.0 ---> structure_configuration_v5.6.json
<br>
<span style="color: darkorange">CAUTION: </span>In case that you already have defined a Pimcore class named "Product", export the class configuration in order to re-upload that later. This is necessary because bulk import replace classes definitions if the class name match. <br>
You can achieve this point directly on Pimcore interface selecting:
Settings -> Data Objects -> Bulk Import 

1. Duplicate the _Resources/Ecommerce/BaseEcommerceConfig.php.example_ file and remove the _.example_ extension.
Edit the created _BaseEcommerceConfig.php_ file and set your own information.
In order to override some **SintraPimcoreBundle** functionalities, properly set the custom bundle namespace.
Check how to [Create a New Bundle](Create-a-New-Bundle-\(Plugin\)) and [How to Customize SintraPimcoreBundle](How-to-Customize-SintraPimcoreBundle).

1. Enable and Install the **SintraPimcoreBundle** by the Pimcore Extensions Manager.
You can achieve this point directly on Pimcore interface selecting:
Tools -> Extensions

<br>Now that you have installed the **SintraPimcoreBundle**, you are free to customize the "Product" class as you like. Keep in mind that the "**sku**" field **is required** by some bundle's functionalities in order to identify a product using a unique key.

Once you have structured your class, you can [Configure a TargetServer for Objects Synchronization](Configure-a-TargetServer-for-Objects-Synchronization).