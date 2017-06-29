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
    1. [Crude Middleware](#middleware)
        1. [Crude Express Middleware](#express-middleware)
        1. [Crude Query Middleware](#query-middleware)
    1. [The Success Handler](#onSuccess)
    1. [The Error Handler](#onError)

## <a name="crude-class">Crude Class</a>

Crude exposes a constructor, otherwise known as a *Class*. For the purposes of this documentation the Crude Constructor will be referred to with a capital C `Crude` while the Crude instance with a small C `crude`.

### <a name="instantiation">Crude Instantiation</a>

The Crude constructor requires two arguments with an optional third, it returns a new instance of Crude.

> ### Crude(route, controller, optExpressApp)
>
>    * **route** `string` The route we want the CRUD routes to apply on.
>    * **controller** `Object` An Object containing the controlling methods as described in the [Crude Controller](#crude-controller).
>    * **optExpressApp** `Express=` Optionally you may define an instance of Express.
>
> *Returns* `Object` A new Crude instance.

Example:

```js
var Crude = require('crude');


var userCrude = Crude('/user', controller);
```

**[ [⬆] ](#TOC)**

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

**[ [⬆] ](#TOC)**

### <a name="crude-enum">Crude Available Enumerations</a>

Crude offers the `crude.CrudeOps` enumeration for all the operations that can be performed, use it on the Success and Error handlers, here are the available key/values:

```js
Crude.CrudOps = {
  CREATE: 'create',
  READ: 'read',
  READ_ONE: 'readOne',
  PAGINATE: 'paginate',
  UPDATE: 'update',
  DELETE: 'delete',
};
```

**[ [⬆] ](#TOC)**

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
>       * **maxPaginateLimit** `number` *Default*: `100` Maximum allowed items to show per page, set to 0 for no limit.
>       * **multiSepKey** `string` *Default*: `,` Separator for multiple filter items, used in GET queries (`/endpoint?id=abc,def`).
>       * **multiQueryAnd** `boolean` *Default*: `false` Set to true to use the `AND` operator on multiple filter items query instead of the default `OR`.
> *Returns* `self` Chain-able.

Example:

```js
var crude = require('crude');

var userCrude = crude('/user', controller);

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

// Add crude routes to express
userCrude.addRoutes(expressApp);
```

**[ [⬆] ](#TOC)**

### <a name="crude-routes">Adding Routes</a>

If the express instance is not available at the moment when you instantiate Crude you may add it later on in your application's booting life-cycle. 

To add the express instance after Crude instantiation use the `addRoutes` method:

> ### crude.addRoute(expressApp)
>
>    * **expressApp** `Express` The Express Instance.
>
> *Returns* `self` The crude instance for chaining.

#### <a name="crude-routes-added">Routes Added by Crude</a>

Whenever an express instance is defined, Crude will add the CRUD REST routes. For each given base route the following routes will be added:

* POST `baseUrl` Will perform a new item creation, returns HTTP Code 201.
    * Use the body to pass the desired data to use for the resource creation.
* GET `baseUrl` Will perform a Read List operation, either paginating or fetching all the records based on configuration.
    * You may add additional query options on the Read List operation as Query fields in the requested url. e.g. **GET** `baseUrl?color=red`. 
    * To perform a date range query use the keywords `from` and `to` with a value that evaluates to a datetime.
    * In the case of pagination the query keyword `page` is used to enforce current page position.
    * In the case of pagination the query keyword `show` will ask how many records to show.
    * In the case of pagination the response will contain the `Link` HTTP Header for indicating relationships between resources. It is based on the [RFC5988](http://tools.ietf.org/html/rfc5988), using the [httplink package](https://github.com/thanpolas/httplink).
    * In the case of pagination the HTTP header `X-query-total` will be populated with the total result count of the current query.
    * You may query for multiple items by separating with a comma or whatever you set in the `multiSepKey` option.
        * `baseUrl?id=abc,def`
        * The multiple items are queried using the `OR` operator by default, if you need the `AND` operator you need to set the option `multiQueryAnd` to true.
* GET `baseUrl/:id` Will perform a Read One item operation.
* PUT `baseUrl/:id` Will perform an Update operation, expected to update the entirety of the resource.
    * Use the body to pass the desired data with which to perform the update.
* PATCH `baseUrl/:id` Will perform an Update operation, expected to update partial attributes of the resource.
    * Use the body to pass the desired data with which to perform the update.
* DELETE `baseUrl/:id` Will perform a Delete operation.

All requests are expected to be JSON formated and accept a JSON response.

> If the *Read One* operation returns an empty result then Crude sends an HTTP 404 code.
> If *Read* or *Read Limit* operations returns an empty result then Crude sends an HTTP 200 code.

HTTP methods were mapped based on [RFC7231 Hypertext Transfer Protocol (HTTP/1.1): Semantics and Content: HTTP Method Definitions](http://tools.ietf.org/html/rfc7231#section-4.3).

**[ [⬆] ](#TOC)**

### <a name="middleware">Crude Middleware</a>

Crude offers two type of Middleware, [Express-Type Middleware](#express-middleware) that apply on routes and [Query-Type Middleware](#query-middleware) that allow you to manipulate the Query right before the controller method is invoked.

#### <a name="express-middleware">Crude Express Middleware</a>

The CRUD methods are exposed as middleware arrays by Crude, you may use them to add middleware. Here is how to do it for each specific CRUD Operation:

* `crude.create.use(middleware)` Add middleware for the create operation.
* `crude.readOne.use(middleware)` Add middleware for the readOne operation.
* `crude.readList.use(middleware)` Add middleware for the readList operation.
* `crude.update.use(middleware)` Add middleware for the update operation.
* `crude.delete.use(middleware)` Add middleware for the delete operation.

Each middleware will get invoked in the order it was defined and always before the final controller method. The middleware will get two arguments, the Request and Response objects.

```js
userCrude.readOne.use(function(req, res, next) {
    if (!req.user) {
        next('Not Authorized');
    } else {
        next();
    }
})
    .use(middleware); // Chainable
```

To apply the same middleware to all Operations you may use the `crude.use()` method:

> #### crude.use(middleware)
>
>    * **middleware** `Function(req, res)` The middleware.
>
> *Returns* `self` The crude instance for chaining.

**[ [⬆] ](#TOC)**

#### <a name="query-middleware">Crude Query Middleware</a>

Crude will construct a Query which will get passed on to the corresponding controller method. The Query will vary based on each method and the client's filtering parameters. You have the ability to manipulate this Query right before the controller method is invoked using the Query Middleware:

* `crude.readOneQuery.use(middleware)` Add query middleware for the readOne operation.
* `crude.readListQuery.use(middleware)` Add query middleware for the readList operation.
* `crude.updateQuery.use(middleware)` Add query middleware for the update operation.
* `crude.deleteQuery.use(middleware)` Add query middleware for the delete operation.

Each middleware will get invoked in the order it was defined and always before the final controller method. The middleware will get three arguments, the *Query*, *Request* and *Response* objects. 

```js
userCrude.readOneQuery.use(function(query, req, res) {
    // enforce user owns the records read
    query.userId = req.user.id;
})
```

The Query middleware are constructed using the [Middlewarify package][middlewarify] so if you want to introduce asynchronicity you need to return a Promise/A+ compatible object:

```js
userCrude.deleteQuery.use(function(query, req, res) {
    return new Promise(function(resolve, reject) {
        db.query(query, function(err, res) {
            if (res.deleted) {
                reject('Record already deleted');
            } else {
                resolve();
            }
        });
    });
});

```

To apply the same Query Middleware to all Operations you may use the `crude.useQuery()` method:

> #### crude.useQuery(middleware)
>
>    * **middleware** `Function(query, req, res)` The middleware.
>

**[ [⬆] ](#TOC)**

### <a name="onSuccess">The Success Handler</a>

You may override the default success handler for all CRUD operations with a custom one.

> ### crude.onSuccess(callback)
>
>    * **callback** `Function(req, res, operation, httpCode, result)` The Success handler.
>
> *Returns* `self` The crude instance for chaining.

The callback will be invoked with the following arguments

* **req** `Object` The express Request Object.
* **res** `Object` The express Response Object.
* **operation** `crude.CrudOps` The operation, a value from the [Crude CrudOps enumeration](#crude-enum).
* **httpCode** `number` The suggested HTTP code to use.
* **result** `*` The result as provided by the Controller method.

**[ [⬆] ](#TOC)**

### <a name="onError">The Error Handler</a>

You may override the default error handler for all CRUD operations with a custom one.

> ### crude.onError(callback)
>
>    * **callback** `Function(req, res, operation, httpCode, err)` The Error handler.
>
> *Returns* `self` The crude instance for chaining.

The callback will be invoked with the following arguments

* **req** `Object` The express Request Object.
* **res** `Object` The express Response Object.
* **operation** `crude.CrudOps` The operation, a value from the [Crude CrudOps enumeration](#crude-enum).
* **httpCode** `number` The suggested HTTP code to use.
* **err** `Error` The error object.

**[ [⬆] ](#TOC)**


[middlewarify]: https://github.com/thanpolas/middlewarify
