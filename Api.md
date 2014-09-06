# Crude API

## <a name='TOC'>Table of Contents</a>

1. [Crude Class](#crude-class)
    1. [Crude Instantiation](#instantiation)
    1. [Crude Controller](#crude-controller)
    1. [Crude Available Enumerations](#crude-enum)

## <a name="crude-class">Crude Class</a>

Crude exposes a constructor, otherwise known as a *Class*.

### <a name="instantiation">Crude Instantiation</a>

The Crude constructor requires two arguments with an optional third, it returns a new instance of Crude.

> ### crude(route, controller, optExpressApp)
>
>    * **route** `string` The route we want the CRUD routes to apply on.
>    * **controller** `Object` An Object containng the controlling methods as described in the [Crude Controller](#crude-controller).
>    * **optExpressApp** `Express=` Optionally you may define an instance of Express.
>
> *Returns* `Object` A new Crude instance.

Example:

```js
var crude = require('crude');


var userCrude = crude('/user', controller);
```

**[[⬆]](#TOC)**

### <a name="crude-controller">The Crude Controller</a>

The Crude constructor requires a controller to use for invoking the right method based on the incoming request. A constroller is nothing but a plain Javascript Object, the following functions are expected to be defined in the object:

* `create(data)` Gets invoked on a Create request, the data provided should be used to create the record.
    * *data* `Object` An object with the data to create the record.
* `read(query)` Gets invoked on a Read request expecting all the records of the specific resource.
    * *query* `Object` An object containing query parameters for fetching the records.
* `readLimit(query, skip, limit)` Gets invoked on a Paginated Read request, expecting a limited set of records for the specific resource.
    * *query* `Object` An object containing query parameters for fetching the records.
    * *skip* `number` How many records to skip.
    * *limit* `number` How many records to fetch.
* `readOne(query)` Gets invoked on a single record request.
    * *query* `Object` An object containing query parameters for fetching the record. Will forcibly contain a query based on the provided `id` of the resource to ensure a single record is selected.
* `update(query, data)` Update a record.
    * *query* `Object` An object containing query parameters for the record to update. Will forcibly contain a query based on the provided `id` of the resource to ensure a single record is selected.
    * *data* `Object` An Object with key/value pairs representing the attributes and values to update with.
* `delete(query)` Gets invoked on a Delete operation.
    * *query* `Object` An object containing query parameters for the record to delete. Will forcibly contain a query based on the provided `id` of the resource to ensure a single record is selected.
* `count(query)` Expects a count of all the records based on the provided query.
    * *query* `Object` An object containing query parameters for the count operation.

Any value returned by the controller methods will be used as output by Crude to the requesting client. __To perform asynchronous operations a Promise should be returned__.

**[[⬆]](#TOC)**

### <a name="crude-enum">Crude Available Enumerations</a>

Crude offers the `crude.CrudeOps` enumeration for all the operations that can be performed, use it on the Success and Error handlers, here are the available key/values:

```js
crude.CrudOps = {
  CREATE: 'create',
  READ: 'read',
  READ_ONE: 'readOne',
  PAGINATE: 'paginate',
  UPDATE: 'update',
  DELETE: 'delete',
};
```

**[[⬆]](#TOC)**



```js
// Configure Crude, default values
domainCrude.config({
    // Map the ID visible in URLs to a DB attribute.
    idField: 'id',

    // Define this key so 'from' & 'to' params query the right attribute
    dateField: 'createdAt',

    // Set to true to check if user owns the item.
    ownUser: false,

    // required by "ownUser" the property in the request object that represents
    // the user id.
    ownUserRequestProperty: null,

    // required by "ownUser" the schema attribute that represents the user id.
    ownUserSchemaProperty: null,

    // Set to false to not paginate.
    pagination: true,

    // Callback to set the pagination query.
    paginateQuery: null,

    // Default item to limit to on pagination.
    paginateLimit: 6,
});
```
