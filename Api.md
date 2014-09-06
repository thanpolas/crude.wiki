# Crude API

## <a name='TOC'>Table of Contents</a>

1. [Crude Class](#crude-class)
    1. [Crude Instantiation](#instantiation)
    1. [Crude Controller](#crude-controller)
    1. [Crude Available Enumerations](#crude-enum)
1. [The Crude Instance](#crude-instance)
    1. [Configure Crude](#config)
    1. [Adding Routes](#crude-routes)
        1. [Routes Added by Crude](#crude-routes-added)

## <a name="crude-class">Crude Class</a>

Crude exposes a constructor, otherwise known as a *Class*.

### <a name="instantiation">Crude Instantiation</a>

The Crude constructor requires two arguments with an optional third, it returns a new instance of Crude.

> ### crude(route, controller, optExpressApp)
>
>    * **route** `string` The route we want the CRUD routes to apply on.
>    * **controller** `Object` An Object containing the controlling methods as described in the [Crude Controller](#crude-controller).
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

The Crude constructor requires a controller to use for invoking the right method based on the incoming request. A controller is nothing but a plain Javascript Object, the following functions are expected to be defined in the object:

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

## <a name="crude-instance">The Crude Instance</a>

Each new Crude instance has the following methods available.

### <a name="config">Configuring Crude</a>

> ### crude.config(options)
>
>    * **options** `Object` A hash of key value pairs configuring Crude.
>       * **idField** `string` *Default*: `id` Define the attribute that is used as id in the resource.
>       * **dateField** `string` *Default*: `createdAt` Define this key so `from` & `to` params query the right attribute.
>       * **pagination** `boolean` *Default*: `true` Define if the Read Operation will perform a pagination or read all records.
>       * **paginateQuery** `function(request)` Optionally define a callback that returns the pagination query based on the provided Request object by Express.
>       * **paginateLimit** `number` *Default*: `6` How many items to show per page on pagination.
>
> *Returns* `self` The crude instance for chaining.

Example:

```js
var crude = require('crude');

var userCrude = crude('/user', controller, expressApp);

// Configure Crude, default values
userCrude.config({
    // Define the attribute that is used as id in the resource.
    idField: 'id',

    // Define this key so 'from' & 'to' params query the right attribute
    dateField: 'createdAt',

    // Set to false to not paginate.
    pagination: true,

    // Callback to set the pagination query.
    paginateQuery: function(req) {return req.query;},

    // Default item to limit to on pagination.
    paginateLimit: 6,
});
```

**[[⬆]](#TOC)**

### <a name="crude-routes">Adding Routes</a>

If the express instance is not available at the moment when you instantiate Crude you may add it later on in your applications booting life-cycle. Whenever an express instance is available to Crude, it will add the CRUD REST routes. To add the express instance after Crude instantiation use the `addRoutes` method:

> ### crude.addRoute(expressApp)
>
>    * **expressApp** `Express` The Express Instance.
>
> *Returns* `self` The crude instance for chaining.

#### <a name="crude-routes-added">Routes Added by Crude</a>

For each given base route on Crude instantiation the following routes will be added:

* POST `baseUrl` Will perform a new item creation, returns HTTP Code 201.
    * Use the body to pass the desired data to use for the resource creation.
* GET `baseUrl` Will perform a Read List operation, either paginating or fetching all the records based on configuration.
    * You may add additional query options on the Read List operation as Query fields in the requested url. e.g. **GET** `baseUrl?color=red`. 
    * To perform a date range query use the keywords `from` and `to` with a value that evaluates to a datetime.
    * In the case of pagination the query keywords `page` and `show` are used to enforce current page position.
    * In the case of pagination the response will contain the `Link` HTTP Header for indicating relationships between resources. It is based on the [RFC5988](http://tools.ietf.org/html/rfc5988), using the [httplink package](https://github.com/thanpolas/httplink)
* GET `baseUrl/:id` Will perform a Read One item operation.
* POST `baseUrl/:id` Will perform an Update operation.
    * Use the body to pass the desired data with which to perform the update.
* DELETE `baseUrl/:id` Will perform a Delete operation.

All requests are expected to be JSON formated and accept a JSON response.

