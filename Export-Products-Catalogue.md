# Export Products Catalogue

We provide an export service that allow you to get a complete json representation of your products catalogue.<br>
This service has been created as a function inside a [Pimcore Controller](https://pimcore.com/docs/5.x/Development_Documentation/MVC/Controller.html); you can find the export signature in the [export_signature.json](https://github.com/Sintraconsulting/pimcore-product-sync-plugin/blob/master/export_signature.json) file.

## Request Input Parameters

The service can be invoked through the route _/sintra_pimcore/api/export_.<br>
The service is paginated, and the following input parameters are managed:

* **timestamp**: it only takes those products that have been modified after the given timestamp
* **offset**: the number of skipped products (default is 0)
* **limit**: the size of the export (default is 100)
* **exportAll**: if 1, export the whole catalogue (ignore offset and limit)

## Output Response

As already thought, the export will produce a physical json file.<br>
There will be also a service response that help developers to manage future calls for the service. Response parameters are:

* **timestamp**: the input timestamp parameter (if given)
* **offset**: the input offset parameter (or the default one)
* **limit**: the input limit parameter (or the default one)
* **productsNumber**: the number of exported products
* **nextPageExists**: tells if another page can be exported (with respect to offset and limit)
* **filename**: name of the physical file that contains the exported products

## NOTES
### Not Managed Field Types (2019-05-13)

Almost all types of Pimcore field are managed in this export service. The following types are the only ones that are not supported:

* Password
* Reverse Many-To-Many Object Relation
* Encrypted Field
* Calculated Value
