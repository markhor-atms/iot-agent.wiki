<a name="Collection"></a>

## Collection ⇐ <code>[ItemGroup](#ItemGroup)</code>
**Kind**: global class  
**Extends:** <code>[ItemGroup](#ItemGroup)</code>  

* [Collection](#Collection) ⇐ <code>[ItemGroup](#ItemGroup)</code>
    * [new Collection([definition], [environments])](#new_Collection_new)
    * _instance_
        * [.variables](#Collection+variables) : <code>[VariableList](#VariableList)</code>
        * [.version](#Collection+version) : <code>[Version](#Version)</code>
        * [.events](#Collection+events) : <code>[EventList](#EventList)</code>
        * [.items](#ItemGroup+items) : <code>PropertyList.&lt;(Item\|ItemGroup)&gt;</code>
        * [.auth](#ItemGroup+auth) : <code>[RequestAuth](#RequestAuth)</code>
        * [.id](#Property+id) : <code>String</code>
        * [.name](#Property+name) : <code>String</code>
        * [.disabled](#Property+disabled) : <code>Boolean</code>
        * [.description](#PropertyBase+description) : <code>[Description](#Description)</code>
        * [.syncVariablesFrom(obj, [track])](#Collection+syncVariablesFrom) ⇒ <code>Object</code>
        * [.syncVariablesTo([obj])](#Collection+syncVariablesTo) ⇒ <code>Object</code>
        * [.toJSON()](#Collection+toJSON) ⇒ <code>Object</code>
        * [.describe(content, [type])](#Property+describe)
        * [.forEachParent([options], iterator)](#PropertyBase+forEachParent)
        * [.findInParents(property)](#PropertyBase+findInParents)
        * [.meta()](#PropertyBase+meta) ⇒ <code>\*</code>
        * [.parent()](#PropertyBase+parent) ⇒ <code>\*</code> &#124; <code>undefined</code>
    * _static_
        * [.isCollection(obj)](#Collection.isCollection) ⇒ <code>Boolean</code>
    * _inner_
        * [~definition](#Collection..definition)

<a name="new_Collection_new"></a>

### new Collection([definition], [environments])
Create or load an instance of [Postman Collection](https://www.getpostman.com/docs/collections) as a JavaScript
object that can be manipulated easily.

A collection lets you group individual requests together. These requests can be further organized into folders to
accurately mirror your API. Requests can also store sample responses when saved in a collection. You can add
metadata like name and description too so that all the information that a developer needs to use your API is
available easily.


| Param | Type | Description |
| --- | --- | --- |
| [definition] | <code>[definition](#Collection..definition)</code> | Pass the initial definition of the collection (name, id, etc) as the `definition` parameter. The definition object is structured exactly as the collection format as defined in [https://www.schema.getpostman.com/](https://www.schema.getpostman.com/). This parameter is optional. That implies that you can create an empty instance of collection and add requests and other properties in order to build a new collection. |
| [environments] | <code>Array.&lt;Object&gt;</code> | The collection instance constructor accepts the second parameter as an array of environment objects. Environments objects store variable definitions that are inherited by [variables](#Collection+variables). These environment variables are usually the ones that are exported from the Postman App to use them with different collections. Refer to Postman [documentation on environment variables](https://www.getpostman.com/docs/environments). |

**Example** *(Load a Collection JSON file from disk)*  
```js
var fs = require('fs'), // needed to read JSON file from disk
    pretty = function (obj) { // function to neatly log the collection object to console
        return require('util').inspect(obj, {colors: true});
    },
    Collection = require('postman-collection').Collection,
    myCollection;

// Load a collection to memory from a JSON file on disk (say, sample-collection.json)
myCollection = new Collection(JSON.stringify(fs.readFileSync('sample-collection.json').toString()));

// log items at root level of the collection
console.log(inspect(myCollection));
```
**Example** *(Create a blank collection and write to file)*  
```js
var fs = require('fs'),
    Collection = require('postman-collection').Collection,
    mycollection;

myCollection = new Collection({
    info: {
        name: "my Collection"
    }
});

// log the collection to console to see its contents
fs.writeFileSync('myCollection.postman_collection', myCollection.toString());
```
<a name="Collection+variables"></a>

### collection.variables : <code>[VariableList](#VariableList)</code>
The `variables` property holds a list of variables that are associated with a Collection. These variables
are stored within a collection so that they can be re-used and replaced in rest of the collection. For
example, if one has a variable named `port` with value `8080`, then one can write a request [Url](#Url)
as `http://localhost:{{port}}/my/endpoint` and that will be replaced to form
`http://localhost:8080/my/endpoint`. **Collection Variables** are like
[environment variables](https://www.getpostman.com/docs/environments), but stored locally within a
collection.

**Kind**: instance property of <code>[Collection](#Collection)</code>  
**Example** *(Creating a collection with variables)*  
```js
var fs = require('fs'),
    Collection = require('postman-collection').Collection,
    mycollection;

// Create a new empty collection.
myCollection = new Collection();

// Add a variable to the collection
myCollection.variables.add({
    id: 'apiBaseUrl',
    value: 'http://timeapi.org',
    type: 'string'
});

//Add a request that uses the variable that we just added.
myCollection.items.add({
    id: 'utc-time-now',
    name: 'Get the current time in UTC',
    request: '{{apiBaseUrl}}/utc/now'
});
```
<a name="Collection+version"></a>

### collection.version : <code>[Version](#Version)</code>
The `version` key in collection is used to express the version of the collection. It is useful in either
tracking development iteration of an API server or the version of an API itself. It can also be used to
represent the number of iterations of the collection as it is updated through its lifetime.

Version is expressed in [semver](http://semver.org/) format.

**Kind**: instance property of <code>[Collection](#Collection)</code>  
**Optional**:   
**See**: [http://semver.org/](http://semver.org/)  
<a name="Collection+events"></a>

### collection.events : <code>[EventList](#EventList)</code>
In this list, one can define the [Script](#Script)s to be executed when an event is triggered. Events are
triggered before certain actions are taken on a Collection, Request, etc. For example, executing a
request causes the `prerequest` and the `test` events to be triggered.

**Kind**: instance property of <code>[Collection](#Collection)</code>  
**Example** *(Executing a common test script for all requests in a collection)*  
```js
var fs = require('fs'), // needed to read JSON file from disk
    Collection = require('postman-collection').Collection,
    myCollection;

// Load a collection to memory from a JSON file on disk (say, sample-collection.json)
myCollection = new Collection(JSON.stringify(fs.readFileSync('sample-collection.json').toString()));

// Add an event listener to the collection that listens to the `test` event.
myCollection.events.add({
    listen: 'test',
    script: {
        exec: 'tests["Status code is 200"] = (responseCode.code === 200)'
    }
});
```
<a name="ItemGroup+items"></a>

### collection.items : <code>PropertyList.&lt;(Item\|ItemGroup)&gt;</code>
This is a [PropertyList](#PropertyList) that holds the list of [Item](#Item)s or [ItemGroup](#ItemGroup)s belonging to a
[Collection](#Collection) or to an [ItemGroup](#ItemGroup). Operation on an individual item in this list can be
performed using various functions available to a [PropertyList](#PropertyList).

**Kind**: instance property of <code>[Collection](#Collection)</code>  
**Example** *(Fetch empty ItemGroups in a list loaded from a file)*  
```js
var fs = require('fs'), // needed to read JSON file from disk
    Collection = require('postman-collection').Collection,
    myCollection,
    emptyGroups;
// Load a collection to memory from a JSON file on disk (say, sample-collection.json)
myCollection = new Collection(JSON.stringify(fs.readFileSync('sample-collection.json').toString()));

// Filter items in Collection root that is an empty ItemGroup
emptyGroups = myCollection.items.filter(function (item) {
    return item && item.items && (item.items.count() === 0);
});

// Log the emptyGroups array to check it's contents
console.log(emptyGroups);
```
<a name="ItemGroup+auth"></a>

### collection.auth : <code>[RequestAuth](#RequestAuth)</code>
One can define the default authentication method required for every item that belongs to this list.
Individual [Request](#Request)s can override this in their own definitions. More on how to define an
authentication method is outlined in the [RequestAuth](#RequestAuth) property.

**Kind**: instance property of <code>[Collection](#Collection)</code>  
**Example** *(Define an entire ItemGroup (folder) or Collection to follow Basic Auth)*  
```js
var fs = require('fs'),
    Collection = require('postman-collection').Collection,
    RequestAuth = require('postman-collection').RequestAuth,
    mycollection;

// Create a collection having two requests
myCollection = new Collection();
myCollection.items.add([
    { name: 'GET Request', request: 'https://postman-echo.com/get?auth=basic' },
    { name: 'PUT Request', request: 'https://postman-echo.com/put?auth=basic' }
]);

// Add basic auth to the Collection, to be applied on all requests.
myCollection.auth = new RequestAuth({
    type: 'basic',
    username: 'postman',
    password: 'password'
});
```
<a name="Property+id"></a>

### collection.id : <code>String</code>
The `id` of the property is a unique string that identifies this property and can be used to refer to
this property from relevant other places. It is a good practice to define the id or let the system
auto generate a UUID if one is not defined for properties that require an `id`.

**Kind**: instance property of <code>[Collection](#Collection)</code>  
**Note**: The property can also be present in the `postman_id` meta in case it is not specified in the
object. An auto-generated property is used wherever one is not specified  
<a name="Property+name"></a>

### collection.name : <code>String</code>
A property can have a distinctive and human-readable name. This is to be used to display the name of the
property within Postman, Newman or other runtimes that consume collection. In certain cases, the absence
of name might cause the runtime to use the `id` as a fallback.

**Kind**: instance property of <code>[Collection](#Collection)</code>  
<a name="Property+disabled"></a>

### collection.disabled : <code>Boolean</code>
This (optional) flag denotes whether this property is disabled or not. Usually, this is helpful when a
property is part of a [PropertyList](#PropertyList). For example, in a PropertyList of [Header](#Header)s, the ones
that are disabled can be filtered out and not processed.

**Kind**: instance property of <code>[Collection](#Collection)</code>  
**Optional**:   
<a name="PropertyBase+description"></a>

### collection.description : <code>[Description](#Description)</code>
The `description` property holds the detailed documentation of any property. The description can be written
in plain text, html or markdown as mentioned in [format](#Description.format) enumeration. It is recommended
that this property be updated using the [describe](#describe) function.

**Kind**: instance property of <code>[Collection](#Collection)</code>  
**See**: Property#describe  
**Example** *(Accessing descriptions of all root items in a collection)*  
```js
var fs = require('fs'), // needed to read JSON file from disk
    Collection = require('postman-collection').Collection,
    myCollection;

// Load a collection to memory from a JSON file on disk (say, sample-collection.json)
myCollection = new Collection(JSON.stringify(fs.readFileSync('sample-collection.json').toString()));

// Log the description of all root items
myCollection.item.all().forEach(function (item) {
    console.log(item.name || 'Untitled Item');
    item.description && console.log(item.description.toString());
});
```
<a name="Collection+syncVariablesFrom"></a>

### collection.syncVariablesFrom(obj, [track]) ⇒ <code>Object</code>
Using this function, one can sync the values of collection variables from a reference object.

**Kind**: instance method of <code>[Collection](#Collection)</code>  

| Param | Type |
| --- | --- |
| obj | <code>Object</code> | 
| [track] | <code>Boolean</code> | 

<a name="Collection+syncVariablesTo"></a>

### collection.syncVariablesTo([obj]) ⇒ <code>Object</code>
Transfer the variables in this scope to an object

**Kind**: instance method of <code>[Collection](#Collection)</code>  

| Param | Type |
| --- | --- |
| [obj] | <code>Object</code> | 

<a name="Collection+toJSON"></a>

### collection.toJSON() ⇒ <code>Object</code>
Convert the collection to JSON compatible plain object

**Kind**: instance method of <code>[Collection](#Collection)</code>  
**Overrides:** <code>[toJSON](#PropertyBase+toJSON)</code>  
<a name="Property+describe"></a>

### collection.describe(content, [type])
This function allows to describe the property for the purpose of detailed identification or documentation
generation. This function sets or updates the `description` child-property of this property.

**Kind**: instance method of <code>[Collection](#Collection)</code>  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| content | <code>String</code> |  | The content of the description can be provided here as a string. Note that it is expected that if the content is formatted in any other way than simple text, it should be specified in the subsequent `type` parameter. |
| [type] | <code>String</code> | <code>&quot;text/plain&quot;</code> | The type of the content can be one of the values mentioned in [format](#Description.format) enumeration - namely `text/plain`, `text/markdown` or `text/html`. |

**Example** *(Add a description to an instance of Collection)*  
```js
 var Collection = require('postman-collection').Collection,
    mycollection;

// create a blank collection
myCollection = new Collection();
myCollection.describe('Hey! This is a cool collection.');

console.log(myCollection.description.toString()); // read the description
```
<a name="PropertyBase+forEachParent"></a>

### collection.forEachParent([options], iterator)
Invokes the given iterator for every parent in the parent chain of the given element.

**Kind**: instance method of <code>[Collection](#Collection)</code>  
**Todo**

- [ ] Cache the results


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [options] | <code>Object</code> &#124; <code>Boolean</code> | <code>{}</code> | A set of options for the parent chain traversal. |
| [options.withRoot] | <code>Boolean</code> | <code>false</code> | Set to true to include the collection object as well. |
| iterator | <code>function</code> |  | The function to call for every parent in the ancestry chain. |

<a name="PropertyBase+findInParents"></a>

### collection.findInParents(property)
Tries to find the given property locally, and then proceeds to lookup in each parent,
going up the chain as necessary.

**Kind**: instance method of <code>[Collection](#Collection)</code>  

| Param | Type |
| --- | --- |
| property | <code>String</code> | 

<a name="PropertyBase+meta"></a>

### collection.meta() ⇒ <code>\*</code>
Returns the meta keys associated with the property

**Kind**: instance method of <code>[Collection](#Collection)</code>  
<a name="PropertyBase+parent"></a>

### collection.parent() ⇒ <code>\*</code> &#124; <code>undefined</code>
Returns the parent of item

**Kind**: instance method of <code>[Collection](#Collection)</code>  
<a name="Collection.isCollection"></a>

### Collection.isCollection(obj) ⇒ <code>Boolean</code>
Check whether an object is an instance of [ItemGroup](#ItemGroup).

**Kind**: static method of <code>[Collection](#Collection)</code>  

| Param | Type |
| --- | --- |
| obj | <code>\*</code> | 

<a name="Collection..definition"></a>

### Collection~definition
The following is the object structure accepted as constructor parameter while calling `new Collection(...)`. It is
also the structure exported when [toJSON](#PropertyBase+toJSON) or [Property#toObjectResolved](Property#toObjectResolved) is called on a
collection instance.

**Kind**: inner typedef of <code>[Collection](#Collection)</code>  
**See**: {ItemGroup~definition} - Since `Collection` inherits [ItemGroup](#ItemGroup), the properties supported by ItemGroup
are applicable as well.  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| info | <code>Object</code> | The meta information regarding the collection is provided as the `info` object. |
| info.id | <code>String</code> | Every collection is identified by the unique value of this property. It is recommended that you maintain the same id since changing the id usually implies that is a different collection than it was originally. |
| info.name | <code>String</code> | A collection's friendly name is defined by this property. You would want to set this field to a value that would allow you to easily identify this collection among a bunch of other collections. |
| info.version | <code>String</code> | Postman allows you to version your collections as they grow, and this field holds the version number. While optional, it is recommended that you use this field to its fullest extent. |
| item | <code>Array.&lt;(Item~definition\|ItemGroup~definition)&gt;</code> | Items are the basic unit for a Postman collection. You can think of them as corresponding to a single API endpoint. Each Item has one request and may have multiple API responses associated with it. |
| variable | <code>[Object.&lt;definition&gt;](#Variable..definition)</code> | Collection variables allow you to define a set of variables, that are a *part of the collection*, as opposed to environments, which are separate entities. |
| version | <code>String</code> &#124; <code>Version~definition</code> | Version of the collection expressed in [semver](http://semver.org/) format. |

**Example** *(JSON definition of an example collection)*  
```js
{
    "info": {
        "name": "My Postman Collection",
        "version": "1.0.0"
    }
    "item": [{
        "request": "{{base-url}}/get"
    }],
    "variables": [{
        "id": "base-url",
        "value": "https://postman-echo.com"
    }]
}
```
<a name="Cookie"></a>

## Cookie ⇐ <code>[PropertyBase](#new_PropertyBase_new)</code>
**Kind**: global class  
**Extends:** <code>[PropertyBase](#new_PropertyBase_new)</code>  

* [Cookie](#Cookie) ⇐ <code>[PropertyBase](#new_PropertyBase_new)</code>
    * [new Cookie([options])](#new_Cookie_new)
    * _instance_
        * [.name](#Cookie+name) : <code>String</code>
        * [.expires](#Cookie+expires) : <code>Date</code> &#124; <code>String</code>
        * [.maxAge](#Cookie+maxAge) : <code>Number</code>
        * [.domain](#Cookie+domain) : <code>String</code>
        * [.path](#Cookie+path) : <code>String</code>
        * [.secure](#Cookie+secure)
        * [.httpOnly](#Cookie+httpOnly)
        * [.hostOnly](#Cookie+hostOnly)
        * [.session](#Cookie+session)
        * [.value](#Cookie+value) : <code>String</code>
        * [.extensions](#Cookie+extensions) : <code>Array</code>
        * [.description](#PropertyBase+description) : <code>[Description](#Description)</code>
        * [.valueOf()](#Cookie+valueOf) ⇒ <code>String</code>
        * [.forEachParent([options], iterator)](#PropertyBase+forEachParent)
        * [.findInParents(property)](#PropertyBase+findInParents)
        * [.toJSON()](#PropertyBase+toJSON)
        * [.meta()](#PropertyBase+meta) ⇒ <code>\*</code>
        * [.parent()](#PropertyBase+parent) ⇒ <code>\*</code> &#124; <code>undefined</code>
    * _static_
        * [.isCookie(obj)](#Cookie.isCookie) ⇒ <code>Boolean</code>
        * [.parse(str)](#Cookie.parse) ⇒ <code>\*</code>
    * _inner_
        * [~definition](#Cookie..definition)

<a name="new_Cookie_new"></a>

### new Cookie([options])
A Postman Cookie definition that comprehensively represents an HTTP Cookie.


| Param | Type | Description |
| --- | --- | --- |
| [options] | <code>[definition](#Cookie..definition)</code> | Pass the initial definition of the Cookie. |

**Example** *(Create a new Cookie)*  
```js
var Cookie = require('postman-collection').Cookie,
    myCookie = new Cookie({
         name: 'my-cookie-name',
         expires: '1464769543832', // UNIX timestamp, in *milliseconds*
         maxAge: '300'  // In seconds. In this case, the Cookie is valid for 5 minutes
         domain: 'something.example.com',
         path: '/',
         secure: false,
         httpOnly: true,
         session: false,
         value: 'my-cookie-value',
         extensions: [{
             key: 'Priority',
             value: 'HIGH'
         }]
    });
```
**Example** *(Parse a Cookie Header)*  
```js
var Cookie = require('postman-collection').Cookie,
    rawHeader = 'myCookie=myValue;Path=/;Expires=Sun, 04-Feb-2018 14:18:27 GMT;Secure;HttpOnly;Priority=HIGH'
    myCookie = new Cookie(rawHeader);

console.log(myCookie.toJSON());
```
<a name="Cookie+name"></a>

### cookie.name : <code>String</code>
The name of the cookie.

**Kind**: instance property of <code>[Cookie](#Cookie)</code>  
<a name="Cookie+expires"></a>

### cookie.expires : <code>Date</code> &#124; <code>String</code>
Expires sets an expiry date for when a cookie gets deleted. It should either be a date object or
timestamp string of date.

**Kind**: instance property of <code>[Cookie](#Cookie)</code>  
**Note**: The value for this option is a date in the format Wdy, DD-Mon-YYYY HH:MM:SS GMT such as
"Sat, 02 May 2009 23:38:25 GMT". Without the expires option, a cookie has a lifespan of a single session.
A session is defined as finished when the browser is shut down, so session cookies exist only while the
browser remains open. If the expires option is set to a date that appears in the past, then the cookie is
immediately deleted in browser.  
**Todo**

- [ ] Accept date object and convert stringified date (timestamp only) to date object

<a name="Cookie+maxAge"></a>

### cookie.maxAge : <code>Number</code>
Max-age sets the time in seconds for when a cookie will be deleted.

**Kind**: instance property of <code>[Cookie](#Cookie)</code>  
<a name="Cookie+domain"></a>

### cookie.domain : <code>String</code>
Indicates the domain(s) for which the cookie should be sent.

**Kind**: instance property of <code>[Cookie](#Cookie)</code>  
**Note**: By default, domain is set to the host name of the page setting the cookie, so the cookie value is sent
whenever a request is made to the same host name. The value set for the domain option must be part of the
host name that is sending the Set-Cookie header. The SDK does not perform this check, but the underlying
client that actually sends the request could do it automatically.  
<a name="Cookie+path"></a>

### cookie.path : <code>String</code>
**Kind**: instance property of <code>[Cookie](#Cookie)</code>  
**Note**: On server, the default value for the path option is the path of the URL that sent the Set-Cookie header.  
<a name="Cookie+secure"></a>

### cookie.secure
A secure cookie will only be sent to the server when a request is made using SSL and the HTTPS protocol.
The idea that the contents of the cookie are of high value and could be potentially damaging to transmit
as clear text.

**Kind**: instance property of <code>[Cookie](#Cookie)</code>  
**Type:**: <code>Boolean</code>  
<a name="Cookie+httpOnly"></a>

### cookie.httpOnly
The idea behind HTTP-only cookies is to instruct a browser that a cookie should never be accessible via
JavaScript through the document.cookie property. This feature was designed as a security measure to help
prevent cross-site scripting (XSS) attacks perpetrated by stealing cookies via JavaScript.

**Kind**: instance property of <code>[Cookie](#Cookie)</code>  
**Type:**: <code>Boolean</code>  
<a name="Cookie+hostOnly"></a>

### cookie.hostOnly
**Kind**: instance property of <code>[Cookie](#Cookie)</code>  
**Type:**: <code>Boolean</code>  
<a name="Cookie+session"></a>

### cookie.session
Indicates whether this is a Session Cookie.

**Kind**: instance property of <code>[Cookie](#Cookie)</code>  
**Type:**: <code>Boolean</code>  
<a name="Cookie+value"></a>

### cookie.value : <code>String</code>
**Kind**: instance property of <code>[Cookie](#Cookie)</code>  
**Note**: The commonly held belief is that cookie values must be URL-encoded, but this is a fallacy even
though it is the de facto implementation. The original specification indicates that only three types of
characters must be encoded: semicolon, comma, and white space. The specification indicates that URL
encoding may be used but stops short of requiring it. The RFC makes no mention of encoding whatsoever.
Still, almost all implementations perform some sort of URL encoding on cookie values.  
<a name="Cookie+extensions"></a>

### cookie.extensions : <code>Array</code>
Any extra parameters that are not strictly a part of the Cookie spec go here.

**Kind**: instance property of <code>[Cookie](#Cookie)</code>  
<a name="PropertyBase+description"></a>

### cookie.description : <code>[Description](#Description)</code>
The `description` property holds the detailed documentation of any property. The description can be written
in plain text, html or markdown as mentioned in [format](#Description.format) enumeration. It is recommended
that this property be updated using the [describe](#describe) function.

**Kind**: instance property of <code>[Cookie](#Cookie)</code>  
**See**: Property#describe  
**Example** *(Accessing descriptions of all root items in a collection)*  
```js
var fs = require('fs'), // needed to read JSON file from disk
    Collection = require('postman-collection').Collection,
    myCollection;

// Load a collection to memory from a JSON file on disk (say, sample-collection.json)
myCollection = new Collection(JSON.stringify(fs.readFileSync('sample-collection.json').toString()));

// Log the description of all root items
myCollection.item.all().forEach(function (item) {
    console.log(item.name || 'Untitled Item');
    item.description && console.log(item.description.toString());
});
```
<a name="Cookie+valueOf"></a>

### cookie.valueOf() ⇒ <code>String</code>
Get the value of this cookie

**Kind**: instance method of <code>[Cookie](#Cookie)</code>  
<a name="PropertyBase+forEachParent"></a>

### cookie.forEachParent([options], iterator)
Invokes the given iterator for every parent in the parent chain of the given element.

**Kind**: instance method of <code>[Cookie](#Cookie)</code>  
**Todo**

- [ ] Cache the results


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [options] | <code>Object</code> &#124; <code>Boolean</code> | <code>{}</code> | A set of options for the parent chain traversal. |
| [options.withRoot] | <code>Boolean</code> | <code>false</code> | Set to true to include the collection object as well. |
| iterator | <code>function</code> |  | The function to call for every parent in the ancestry chain. |

<a name="PropertyBase+findInParents"></a>

### cookie.findInParents(property)
Tries to find the given property locally, and then proceeds to lookup in each parent,
going up the chain as necessary.

**Kind**: instance method of <code>[Cookie](#Cookie)</code>  

| Param | Type |
| --- | --- |
| property | <code>String</code> | 

<a name="PropertyBase+toJSON"></a>

### cookie.toJSON()
Returns the JSON representation of a property, which conforms to the way it is defined in a collection.
You can use this method to get the instantaneous representation of any property, including a [Collection](#Collection).

**Kind**: instance method of <code>[Cookie](#Cookie)</code>  
<a name="PropertyBase+meta"></a>

### cookie.meta() ⇒ <code>\*</code>
Returns the meta keys associated with the property

**Kind**: instance method of <code>[Cookie](#Cookie)</code>  
<a name="PropertyBase+parent"></a>

### cookie.parent() ⇒ <code>\*</code> &#124; <code>undefined</code>
Returns the parent of item

**Kind**: instance method of <code>[Cookie](#Cookie)</code>  
<a name="Cookie.isCookie"></a>

### Cookie.isCookie(obj) ⇒ <code>Boolean</code>
Check whether an object is an instance of PostmanCookie.

**Kind**: static method of <code>[Cookie](#Cookie)</code>  

| Param | Type |
| --- | --- |
| obj | <code>\*</code> | 

<a name="Cookie.parse"></a>

### Cookie.parse(str) ⇒ <code>\*</code>
Cookie header parser

**Kind**: static method of <code>[Cookie](#Cookie)</code>  
**Returns**: <code>\*</code> - A plain cookie options object, use it to create a new Cookie  

| Param |
| --- |
| str | 

<a name="Cookie..definition"></a>

### Cookie~definition
The following is the object structure accepted as constructor parameter while calling `new Cookie(...)`. It is
also the structure exported when [toJSON](#PropertyBase+toJSON) or [Property#toObjectResolved](Property#toObjectResolved) is called on a
Cookie instance.

**Kind**: inner typedef of <code>[Cookie](#Cookie)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| key | <code>String</code> | The name of the cookie. Some call it the "name". |
| value | <code>String</code> | The value stored in the Cookie |
| expires | <code>String</code> | Expires sets an expiry date for when a coo0kie gets deleted. It should either be a date object or timestamp string of date. |
| maxAge | <code>Number</code> | Max-age sets the time in seconds for when a cookie will be deleted. |
| domain | <code>String</code> | Indicates the domain(s) for which the cookie should be sent. |
| path | <code>String</code> | Limits the scope of the cookie to a specified path, e.g: "/accounts" |
| secure | <code>Boolean</code> | A secure cookie will only be sent to the server when a request is made using SSL and the HTTPS protocol. The idea that the contents of the cookie are of high value and could be potentially damaging to transmit as clear text. |
| httpOnly | <code>Boolean</code> | The idea behind HTTP-only cookies is to instruct a browser that a cookie should never be accessible via JavaScript through the document.cookie property. This feature was designed as a security measure to help prevent cross-site scripting (XSS) attacks perpetrated by stealing cookies via JavaScript. |
| hostOnly | <code>Boolean</code> | Indicates that this cookie is only valid for the given domain (and not its parent or child domains.) |
| session | <code>Boolean</code> | Indicates whether this is a Session Cookie. (A transient cookie, which is deleted at the end of an HTTP session.) |
| extensions | <code>Array</code> | Any extra attributes that are extensions to the original Cookie specification can be specified here. |
| extensions[].key | <code>String</code> | Name of the extension. |
| extensions[].value | <code>String</code> | Value of the extension |

**Example** *(JSON definition of an example collection)*  
```js
{
    key: 'my-cookie-name',
    expires: '1464769543832', // UNIX timestamp, in *milliseconds*
    maxAge: '300'  // In seconds. In this case, the Cookie is valid for 5 minutes
    domain: 'something.example.com',
    path: '/',
    secure: false,
    httpOnly: true,
    session: false,
    value: 'my-cookie-value',
    extensions: [{
        key: 'Priority',
        value: 'HIGH'
    }]
}
```
<a name="Description"></a>

## Description
**Kind**: global class  

* [Description](#Description)
    * [new Description([definition])](#new_Description_new)
    * _instance_
        * [.content](#Description+content) : <code>String</code>
        * [.type](#Description+type) : <code>String</code>
        * [.update(content, [type])](#Description+update)
        * [.toString()](#Description+toString) ⇒ <code>String</code>
        * [.toJSON()](#Description+toJSON) ⇒ <code>Object</code>
    * _static_
        * [.format](#Description.format) : <code>enum</code>
        * [.isDescription(obj)](#Description.isDescription) ⇒ <code>Boolean</code>
    * _inner_
        * [~definition](#Description..definition)

<a name="new_Description_new"></a>

### new Description([definition])
This is one of the properties that are (if provided) processed by all other properties. Any property can have an
instance of `Description` property assigned to it with the key name `description` and it should be treated as
something that "describes" the property within which it belongs. Usually this property is used to generate
documentation and other contextual information for a property in a Collection.


| Param | Type | Description |
| --- | --- | --- |
| [definition] | <code>[definition](#Description..definition)</code> &#124; <code>String</code> | The content of the description can be passed as a string when it is in `text/plain` format or otherwise be sent as part of an object adhering to the [definition](#Description..definition) structure having `content` and `format`. |

**Example** *(Add a description to an instance of Collection)*  
```js
 var SDK = require('postman-collection'),
    Collection = SDK.Collection,
    Description = SDK.Description,
    mycollection;

// create a blank collection
myCollection = new Collection();
myCollection.description = new Description({
    content: '&lt;h1&gt;Hello World&lt;/h1&gt;&lt;p&gt;I am a Collection&lt;/p&gt;',
    type: 'text/html'
});

// alternatively, you could also use the `.describe` method of any property to set or update the description of the
// property.
myCollection.describe('Hey! This is a cool collection.');
```
<a name="Description+content"></a>

### description.content : <code>String</code>
The raw content of the description

**Kind**: instance property of <code>[Description](#Description)</code>  
<a name="Description+type"></a>

### description.type : <code>String</code>
The mime-type of the description.

**Kind**: instance property of <code>[Description](#Description)</code>  
<a name="Description+update"></a>

### description.update(content, [type])
Updates the content of this description property.

**Kind**: instance method of <code>[Description](#Description)</code>  
**Todo**

- [ ] parse version of description


| Param | Type |
| --- | --- |
| content | <code>String</code> &#124; <code>[definition](#Description..definition)</code> | 
| [type] | <code>String</code> | 

<a name="Description+toString"></a>

### description.toString() ⇒ <code>String</code>
Processes the Description with the appropriate formatter as defined by [Description.type](Description.type)

**Kind**: instance method of <code>[Description](#Description)</code>  
<a name="Description+toJSON"></a>

### description.toJSON() ⇒ <code>Object</code>
Creates a JSON representation of the Description (as a plain Javascript object).

**Kind**: instance method of <code>[Description](#Description)</code>  
<a name="Description.format"></a>

### Description.format : <code>enum</code>
The default and supported description format handlers.

**Kind**: static enum of <code>[Description](#Description)</code>  
**Read only**: true  
**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| &quot;text/plain&quot; | <code>function</code> | <code></code> | Escapes HTML characters in the description content, and returns the result. |
| &quot;text/markdown&quot; | <code>function</code> | <code></code> | Returns HTML string generated after rendering raw markdown. |
| &quot;text/html&quot; | <code>function</code> | <code></code> | Removes blacklisted HTML tags from the Description. |

<a name="Description.isDescription"></a>

### Description.isDescription(obj) ⇒ <code>Boolean</code>
Checks whether a property is an instance of Description object.

**Kind**: static method of <code>[Description](#Description)</code>  

| Param | Type |
| --- | --- |
| obj | <code>\*</code> | 

<a name="Description..definition"></a>

### Description~definition
**Kind**: inner typedef of <code>[Description](#Description)</code>  
**Properties**

| Name | Type |
| --- | --- |
| content | <code>String</code> | 
| format | <code>String</code> | 

<a name="EventList"></a>

## EventList ⇐ <code>[PropertyList](#PropertyList)</code>
**Kind**: global class  
**Extends:** <code>[PropertyList](#PropertyList)</code>  

* [EventList](#EventList) ⇐ <code>[PropertyList](#PropertyList)</code>
    * [new EventList()](#new_EventList_new)
    * _instance_
        * [.listeners(name)](#EventList+listeners) ⇒ <code>Array.&lt;event&gt;</code>
        * [.listenersOwn(name)](#EventList+listenersOwn) ⇒ <code>[Event](#Event)</code>
        * [.insert(item, [before])](#PropertyList+insert)
        * [.insertAfter(item, [after])](#PropertyList+insertAfter)
        * [.append(item)](#PropertyList+append)
        * [.prepend(item)](#PropertyList+prepend)
        * [.add(item)](#PropertyList+add)
        * [.remove(predicate, context)](#PropertyList+remove)
        * [.clear()](#PropertyList+clear)
        * [.populate(items)](#PropertyList+populate)
        * [.repopulate(items)](#PropertyList+repopulate)
        * [.all()](#PropertyList+all) ⇒ <code>Object</code>
        * [.one(id)](#PropertyList+one) ⇒ <code>PropertyList.Type</code>
        * [.get(key)](#PropertyList+get) ⇒ <code>PropertyList.Type</code>
        * [.each()](#PropertyList+each)
        * [.filter(rule)](#PropertyList+filter)
        * [.find(rule, [context])](#PropertyList+find) ⇒ <code>[Item](#Item)</code> &#124; <code>[ItemGroup](#ItemGroup)</code>
        * [.map(iterator, context)](#PropertyList+map)
        * [.count()](#PropertyList+count) ⇒ <code>Number</code>
        * [.idx(index)](#PropertyList+idx) ⇒ <code>PropertyList.Type</code>
        * [.indexOf(item)](#PropertyList+indexOf) ⇒ <code>Number</code>
        * [.has(item)](#PropertyList+has) ⇒ <code>Boolean</code>
        * [.eachParent(iterator, [context])](#PropertyList+eachParent)
        * [.toObject()](#PropertyList+toObject) ⇒ <code>Object</code>
        * [.toString()](#PropertyList+toString) ⇒ <code>String</code>
    * _static_
        * [.isEventList(obj)](#EventList.isEventList) ⇒ <code>boolean</code>

<a name="new_EventList_new"></a>

### new EventList()
A type of [PropertyList](#PropertyList), EventList handles resolving events from parents. If an [ItemGroup](#ItemGroup) contains
a set of events, each [Item](#Item) in that group will inherit those events from its parent, and so on.

<a name="EventList+listeners"></a>

### eventList.listeners(name) ⇒ <code>Array.&lt;event&gt;</code>
Returns an array of listeners filtered by the listener name

**Kind**: instance method of <code>[EventList](#EventList)</code>  

| Param | Type |
| --- | --- |
| name | <code>String</code> | 

<a name="EventList+listenersOwn"></a>

### eventList.listenersOwn(name) ⇒ <code>[Event](#Event)</code>
Returns all events with specific listeners only within this list. Refer to [listeners](#EventList+listeners) for
procuring all inherited events

**Kind**: instance method of <code>[EventList](#EventList)</code>  

| Param | Type |
| --- | --- |
| name | <code>string</code> | 

<a name="PropertyList+insert"></a>

### eventList.insert(item, [before])
Insert an element at the end of this list. When a reference member specified via second parameter is found, the
member is inserted at an index before the reference member.

**Kind**: instance method of <code>[EventList](#EventList)</code>  

| Param | Type |
| --- | --- |
| item | <code>PropertyList.Type</code> | 
| [before] | <code>PropertyList.Type</code> &#124; <code>String</code> | 

<a name="PropertyList+insertAfter"></a>

### eventList.insertAfter(item, [after])
Insert an element at the end of this list. When a reference member specified via second parameter is found, the
member is inserted at an index after the reference member.

**Kind**: instance method of <code>[EventList](#EventList)</code>  

| Param | Type |
| --- | --- |
| item | <code>PropertyList.Type</code> | 
| [after] | <code>PropertyList.Type</code> &#124; <code>String</code> | 

<a name="PropertyList+append"></a>

### eventList.append(item)
Adds or moves an item to the end of this list

**Kind**: instance method of <code>[EventList](#EventList)</code>  

| Param | Type |
| --- | --- |
| item | <code>PropertyList.Type</code> | 

<a name="PropertyList+prepend"></a>

### eventList.prepend(item)
Adds or moves an item to the beginning of this list

**Kind**: instance method of <code>[EventList](#EventList)</code>  

| Param | Type |
| --- | --- |
| item | <code>PropertyList.Type</code> | 

<a name="PropertyList+add"></a>

### eventList.add(item)
Add an item or item definition to this list

**Kind**: instance method of <code>[EventList](#EventList)</code>  
**Todo**

- [ ] - remove item from original parent if already it has a parent
- validate that the original parent's constructor matches this parent's constructor


| Param | Type |
| --- | --- |
| item | <code>Object</code> &#124; <code>PropertyList.Type</code> | 

<a name="PropertyList+remove"></a>

### eventList.remove(predicate, context)
Removes all elements from the PropertyList for which the predicate returns truthy.

**Kind**: instance method of <code>[EventList](#EventList)</code>  

| Param | Type | Description |
| --- | --- | --- |
| predicate | <code>function</code> &#124; <code>String</code> &#124; <code>Type</code> |  |
| context | <code>Object</code> | Optional context to bind the predicate to. |

<a name="PropertyList+clear"></a>

### eventList.clear()
Removes all items in the list

**Kind**: instance method of <code>[EventList](#EventList)</code>  
<a name="PropertyList+populate"></a>

### eventList.populate(items)
Load one or more items

**Kind**: instance method of <code>[EventList](#EventList)</code>  

| Param | Type |
| --- | --- |
| items | <code>Object</code> &#124; <code>Array</code> | 

<a name="PropertyList+repopulate"></a>

### eventList.repopulate(items)
Clears the list and adds new items.

**Kind**: instance method of <code>[EventList](#EventList)</code>  

| Param | Type |
| --- | --- |
| items | <code>Object</code> &#124; <code>Array</code> | 

<a name="PropertyList+all"></a>

### eventList.all() ⇒ <code>Object</code>
Returns a map of all items

**Kind**: instance method of <code>[EventList](#EventList)</code>  
<a name="PropertyList+one"></a>

### eventList.one(id) ⇒ <code>PropertyList.Type</code>
Get Item in this list by `ID` reference. If multiple values are allowed, the last value is returned.

**Kind**: instance method of <code>[EventList](#EventList)</code>  

| Param | Type |
| --- | --- |
| id | <code>String</code> | 

<a name="PropertyList+get"></a>

### eventList.get(key) ⇒ <code>PropertyList.Type</code>
Get the value of an item in this list. This is similar to [PropertyList.one](PropertyList.one) barring the fact that it
returns the value of the underlying type of the list content instead of the item itself.

**Kind**: instance method of <code>[EventList](#EventList)</code>  

| Param | Type |
| --- | --- |
| key | <code>String</code> &#124; <code>function</code> | 

<a name="PropertyList+each"></a>

### eventList.each()
Iterate on each item of this list

**Kind**: instance method of <code>[EventList](#EventList)</code>  
<a name="PropertyList+filter"></a>

### eventList.filter(rule)
**Kind**: instance method of <code>[EventList](#EventList)</code>  

| Param | Type |
| --- | --- |
| rule | <code>function</code> | 

<a name="PropertyList+find"></a>

### eventList.find(rule, [context]) ⇒ <code>[Item](#Item)</code> &#124; <code>[ItemGroup](#ItemGroup)</code>
Find an item within the item group

**Kind**: instance method of <code>[EventList](#EventList)</code>  

| Param | Type |
| --- | --- |
| rule | <code>function</code> | 
| [context] | <code>Object</code> | 

<a name="PropertyList+map"></a>

### eventList.map(iterator, context)
Iterates over the property list.

**Kind**: instance method of <code>[EventList](#EventList)</code>  

| Param | Type | Description |
| --- | --- | --- |
| iterator | <code>function</code> | Function to call on each item. |
| context |  | Optional context, defaults to the PropertyList itself. |

<a name="PropertyList+count"></a>

### eventList.count() ⇒ <code>Number</code>
Returns the length of the PropertyList

**Kind**: instance method of <code>[EventList](#EventList)</code>  
<a name="PropertyList+idx"></a>

### eventList.idx(index) ⇒ <code>PropertyList.Type</code>
Get a member of this list by it's index

**Kind**: instance method of <code>[EventList](#EventList)</code>  

| Param | Type |
| --- | --- |
| index | <code>Number</code> | 

<a name="PropertyList+indexOf"></a>

### eventList.indexOf(item) ⇒ <code>Number</code>
Find the index of an item in this list

**Kind**: instance method of <code>[EventList](#EventList)</code>  

| Param | Type |
| --- | --- |
| item | <code>String</code> &#124; <code>Object</code> | 

<a name="PropertyList+has"></a>

### eventList.has(item) ⇒ <code>Boolean</code>
Check whether an item exists in this list

**Kind**: instance method of <code>[EventList](#EventList)</code>  

| Param | Type |
| --- | --- |
| item | <code>String</code> &#124; <code>PropertyList.Type</code> | 

<a name="PropertyList+eachParent"></a>

### eventList.eachParent(iterator, [context])
Iterates over all parents of the property list

**Kind**: instance method of <code>[EventList](#EventList)</code>  

| Param | Type |
| --- | --- |
| iterator | <code>function</code> | 
| [context] | <code>Object</code> | 

<a name="PropertyList+toObject"></a>

### eventList.toObject() ⇒ <code>Object</code>
Converts a list of Properties into an object where key is `_postman_propertyIndexKey` and value is determined
by the `valueOf` function

**Kind**: instance method of <code>[EventList](#EventList)</code>  
<a name="PropertyList+toString"></a>

### eventList.toString() ⇒ <code>String</code>
Adds ability to convert a list to a string provided it's underlying format has unparse function defined

**Kind**: instance method of <code>[EventList](#EventList)</code>  
<a name="EventList.isEventList"></a>

### EventList.isEventList(obj) ⇒ <code>boolean</code>
Checks if the given object is an EventList.

**Kind**: static method of <code>[EventList](#EventList)</code>  

| Param |
| --- |
| obj | 

<a name="Event"></a>

## Event ⇐ <code>[Property](#Property)</code>
**Kind**: global class  
**Extends:** <code>[Property](#Property)</code>  

* [Event](#Event) ⇐ <code>[Property](#Property)</code>
    * [new Event(definition)](#new_Event_new)
    * _instance_
        * [.listen](#Event+listen) : <code>String</code>
        * [.script](#Event+script) : <code>[Script](#Script)</code>
        * [.id](#Property+id) : <code>String</code>
        * [.name](#Property+name) : <code>String</code>
        * [.disabled](#Property+disabled) : <code>Boolean</code>
        * [.description](#PropertyBase+description) : <code>[Description](#Description)</code>
        * [.update(definition)](#Event+update)
        * [.describe(content, [type])](#Property+describe)
        * [.forEachParent([options], iterator)](#PropertyBase+forEachParent)
        * [.findInParents(property)](#PropertyBase+findInParents)
        * [.toJSON()](#PropertyBase+toJSON)
        * [.meta()](#PropertyBase+meta) ⇒ <code>\*</code>
        * [.parent()](#PropertyBase+parent) ⇒ <code>\*</code> &#124; <code>undefined</code>
    * _inner_
        * [~definition](#Event..definition)

<a name="new_Event_new"></a>

### new Event(definition)
A Postman event definition that refers to an event to be listened to and a script reference or definition to be
executed.


| Param | Type | Description |
| --- | --- | --- |
| definition | <code>[definition](#Event..definition)</code> | Pass the initial definition of the event as the options parameter. |

<a name="Event+listen"></a>

### event.listen : <code>String</code>
Name of the event that this instance is intended to listen to.

**Kind**: instance property of <code>[Event](#Event)</code>  
<a name="Event+script"></a>

### event.script : <code>[Script](#Script)</code>
The script that is to be executed when this event is triggered.

**Kind**: instance property of <code>[Event](#Event)</code>  
<a name="Property+id"></a>

### event.id : <code>String</code>
The `id` of the property is a unique string that identifies this property and can be used to refer to
this property from relevant other places. It is a good practice to define the id or let the system
auto generate a UUID if one is not defined for properties that require an `id`.

**Kind**: instance property of <code>[Event](#Event)</code>  
**Note**: The property can also be present in the `postman_id` meta in case it is not specified in the
object. An auto-generated property is used wherever one is not specified  
<a name="Property+name"></a>

### event.name : <code>String</code>
A property can have a distinctive and human-readable name. This is to be used to display the name of the
property within Postman, Newman or other runtimes that consume collection. In certain cases, the absence
of name might cause the runtime to use the `id` as a fallback.

**Kind**: instance property of <code>[Event](#Event)</code>  
<a name="Property+disabled"></a>

### event.disabled : <code>Boolean</code>
This (optional) flag denotes whether this property is disabled or not. Usually, this is helpful when a
property is part of a [PropertyList](#PropertyList). For example, in a PropertyList of [Header](#Header)s, the ones
that are disabled can be filtered out and not processed.

**Kind**: instance property of <code>[Event](#Event)</code>  
**Optional**:   
<a name="PropertyBase+description"></a>

### event.description : <code>[Description](#Description)</code>
The `description` property holds the detailed documentation of any property. The description can be written
in plain text, html or markdown as mentioned in [format](#Description.format) enumeration. It is recommended
that this property be updated using the [describe](#describe) function.

**Kind**: instance property of <code>[Event](#Event)</code>  
**See**: Property#describe  
**Example** *(Accessing descriptions of all root items in a collection)*  
```js
var fs = require('fs'), // needed to read JSON file from disk
    Collection = require('postman-collection').Collection,
    myCollection;

// Load a collection to memory from a JSON file on disk (say, sample-collection.json)
myCollection = new Collection(JSON.stringify(fs.readFileSync('sample-collection.json').toString()));

// Log the description of all root items
myCollection.item.all().forEach(function (item) {
    console.log(item.name || 'Untitled Item');
    item.description && console.log(item.description.toString());
});
```
<a name="Event+update"></a>

### event.update(definition)
Update an event

**Kind**: instance method of <code>[Event](#Event)</code>  

| Param | Type |
| --- | --- |
| definition | <code>[definition](#Event..definition)</code> | 

<a name="Property+describe"></a>

### event.describe(content, [type])
This function allows to describe the property for the purpose of detailed identification or documentation
generation. This function sets or updates the `description` child-property of this property.

**Kind**: instance method of <code>[Event](#Event)</code>  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| content | <code>String</code> |  | The content of the description can be provided here as a string. Note that it is expected that if the content is formatted in any other way than simple text, it should be specified in the subsequent `type` parameter. |
| [type] | <code>String</code> | <code>&quot;text/plain&quot;</code> | The type of the content can be one of the values mentioned in [format](#Description.format) enumeration - namely `text/plain`, `text/markdown` or `text/html`. |

**Example** *(Add a description to an instance of Collection)*  
```js
 var Collection = require('postman-collection').Collection,
    mycollection;

// create a blank collection
myCollection = new Collection();
myCollection.describe('Hey! This is a cool collection.');

console.log(myCollection.description.toString()); // read the description
```
<a name="PropertyBase+forEachParent"></a>

### event.forEachParent([options], iterator)
Invokes the given iterator for every parent in the parent chain of the given element.

**Kind**: instance method of <code>[Event](#Event)</code>  
**Todo**

- [ ] Cache the results


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [options] | <code>Object</code> &#124; <code>Boolean</code> | <code>{}</code> | A set of options for the parent chain traversal. |
| [options.withRoot] | <code>Boolean</code> | <code>false</code> | Set to true to include the collection object as well. |
| iterator | <code>function</code> |  | The function to call for every parent in the ancestry chain. |

<a name="PropertyBase+findInParents"></a>

### event.findInParents(property)
Tries to find the given property locally, and then proceeds to lookup in each parent,
going up the chain as necessary.

**Kind**: instance method of <code>[Event](#Event)</code>  

| Param | Type |
| --- | --- |
| property | <code>String</code> | 

<a name="PropertyBase+toJSON"></a>

### event.toJSON()
Returns the JSON representation of a property, which conforms to the way it is defined in a collection.
You can use this method to get the instantaneous representation of any property, including a [Collection](#Collection).

**Kind**: instance method of <code>[Event](#Event)</code>  
<a name="PropertyBase+meta"></a>

### event.meta() ⇒ <code>\*</code>
Returns the meta keys associated with the property

**Kind**: instance method of <code>[Event](#Event)</code>  
<a name="PropertyBase+parent"></a>

### event.parent() ⇒ <code>\*</code> &#124; <code>undefined</code>
Returns the parent of item

**Kind**: instance method of <code>[Event](#Event)</code>  
<a name="Event..definition"></a>

### Event~definition
**Kind**: inner typedef of <code>[Event](#Event)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| listen | <code>String</code> | The event-name that this script will be called for. Usually either "test" or "prerequest" |
| script | <code>[Script](#Script)</code> &#124; <code>String</code> | A [Script](#Script) instance that will be executed on this event. In case of a string, a new [Script](#Script) is created. |

**Example** *(Constructing an event)*  
```js
var Event = require('postman-collection').Event,
    rawEvent = {
        listen: 'test',
        script: 'tests["response code is 401"] = responseCode.code === 401'
    },
    myEvent;
myEvent = new Event(rawEvent);
```
<a name="FormParam"></a>

## FormParam
**Kind**: global class  

* [FormParam](#FormParam)
    * [new FormParam(options)](#new_FormParam_new)
    * _instance_
        * [.toString()](#FormParam+toString) ⇒ <code>String</code>
    * _static_
        * [.parse](#FormParam.parse) ⇒ <code>Array</code>
    * _inner_
        * [~definition](#FormParam..definition)

<a name="new_FormParam_new"></a>

### new FormParam(options)
Represents a Form Data parameter, which can exist in request body.


| Param | Type | Description |
| --- | --- | --- |
| options | <code>[definition](#FormParam..definition)</code> | Pass the initial definition of the form data parameter. |

<a name="FormParam+toString"></a>

### formParam.toString() ⇒ <code>String</code>
Converts the FormParameter to a single param string

**Kind**: instance method of <code>[FormParam](#FormParam)</code>  
<a name="FormParam.parse"></a>

### FormParam.parse ⇒ <code>Array</code>
Parse a form data string into an array of objects, where each object contains a key and a value.

**Kind**: static property of <code>[FormParam](#FormParam)</code>  
**Todo**

- [ ] implement this, not implemented yet.


| Param | Type |
| --- | --- |
| formdata | <code>String</code> | 

<a name="FormParam..definition"></a>

### FormParam~definition
**Kind**: inner typedef of <code>[FormParam](#FormParam)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| key | <code>String</code> | The name ("key") of the form data parameter. |
| value | <code>String</code> | The value of the parameter. |

<a name="HeaderList"></a>

## HeaderList ⇐ <code>[PropertyList](#PropertyList)</code>
**Kind**: global class  
**Extends:** <code>[PropertyList](#PropertyList)</code>  

* [HeaderList](#HeaderList) ⇐ <code>[PropertyList](#PropertyList)</code>
    * [new HeaderList()](#new_HeaderList_new)
    * _instance_
        * [.contentSize()](#HeaderList+contentSize) ⇒ <code>Number</code>
        * [.insert(item, [before])](#PropertyList+insert)
        * [.insertAfter(item, [after])](#PropertyList+insertAfter)
        * [.append(item)](#PropertyList+append)
        * [.prepend(item)](#PropertyList+prepend)
        * [.add(item)](#PropertyList+add)
        * [.remove(predicate, context)](#PropertyList+remove)
        * [.clear()](#PropertyList+clear)
        * [.populate(items)](#PropertyList+populate)
        * [.repopulate(items)](#PropertyList+repopulate)
        * [.all()](#PropertyList+all) ⇒ <code>Object</code>
        * [.one(id)](#PropertyList+one) ⇒ <code>PropertyList.Type</code>
        * [.get(key)](#PropertyList+get) ⇒ <code>PropertyList.Type</code>
        * [.each()](#PropertyList+each)
        * [.filter(rule)](#PropertyList+filter)
        * [.find(rule, [context])](#PropertyList+find) ⇒ <code>[Item](#Item)</code> &#124; <code>[ItemGroup](#ItemGroup)</code>
        * [.map(iterator, context)](#PropertyList+map)
        * [.count()](#PropertyList+count) ⇒ <code>Number</code>
        * [.idx(index)](#PropertyList+idx) ⇒ <code>PropertyList.Type</code>
        * [.indexOf(item)](#PropertyList+indexOf) ⇒ <code>Number</code>
        * [.has(item)](#PropertyList+has) ⇒ <code>Boolean</code>
        * [.eachParent(iterator, [context])](#PropertyList+eachParent)
        * [.toObject()](#PropertyList+toObject) ⇒ <code>Object</code>
        * [.toString()](#PropertyList+toString) ⇒ <code>String</code>
    * _static_
        * [.isHeaderList(obj)](#HeaderList.isHeaderList) ⇒ <code>Boolean</code>

<a name="new_HeaderList_new"></a>

### new HeaderList()
Contains a list of header elements

<a name="HeaderList+contentSize"></a>

### headerList.contentSize() ⇒ <code>Number</code>
Gets size of a list of headers excluding standard header prefix.

**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  
<a name="PropertyList+insert"></a>

### headerList.insert(item, [before])
Insert an element at the end of this list. When a reference member specified via second parameter is found, the
member is inserted at an index before the reference member.

**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  

| Param | Type |
| --- | --- |
| item | <code>PropertyList.Type</code> | 
| [before] | <code>PropertyList.Type</code> &#124; <code>String</code> | 

<a name="PropertyList+insertAfter"></a>

### headerList.insertAfter(item, [after])
Insert an element at the end of this list. When a reference member specified via second parameter is found, the
member is inserted at an index after the reference member.

**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  

| Param | Type |
| --- | --- |
| item | <code>PropertyList.Type</code> | 
| [after] | <code>PropertyList.Type</code> &#124; <code>String</code> | 

<a name="PropertyList+append"></a>

### headerList.append(item)
Adds or moves an item to the end of this list

**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  

| Param | Type |
| --- | --- |
| item | <code>PropertyList.Type</code> | 

<a name="PropertyList+prepend"></a>

### headerList.prepend(item)
Adds or moves an item to the beginning of this list

**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  

| Param | Type |
| --- | --- |
| item | <code>PropertyList.Type</code> | 

<a name="PropertyList+add"></a>

### headerList.add(item)
Add an item or item definition to this list

**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  
**Todo**

- [ ] - remove item from original parent if already it has a parent
- validate that the original parent's constructor matches this parent's constructor


| Param | Type |
| --- | --- |
| item | <code>Object</code> &#124; <code>PropertyList.Type</code> | 

<a name="PropertyList+remove"></a>

### headerList.remove(predicate, context)
Removes all elements from the PropertyList for which the predicate returns truthy.

**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  

| Param | Type | Description |
| --- | --- | --- |
| predicate | <code>function</code> &#124; <code>String</code> &#124; <code>Type</code> |  |
| context | <code>Object</code> | Optional context to bind the predicate to. |

<a name="PropertyList+clear"></a>

### headerList.clear()
Removes all items in the list

**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  
<a name="PropertyList+populate"></a>

### headerList.populate(items)
Load one or more items

**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  

| Param | Type |
| --- | --- |
| items | <code>Object</code> &#124; <code>Array</code> | 

<a name="PropertyList+repopulate"></a>

### headerList.repopulate(items)
Clears the list and adds new items.

**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  

| Param | Type |
| --- | --- |
| items | <code>Object</code> &#124; <code>Array</code> | 

<a name="PropertyList+all"></a>

### headerList.all() ⇒ <code>Object</code>
Returns a map of all items

**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  
<a name="PropertyList+one"></a>

### headerList.one(id) ⇒ <code>PropertyList.Type</code>
Get Item in this list by `ID` reference. If multiple values are allowed, the last value is returned.

**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  

| Param | Type |
| --- | --- |
| id | <code>String</code> | 

<a name="PropertyList+get"></a>

### headerList.get(key) ⇒ <code>PropertyList.Type</code>
Get the value of an item in this list. This is similar to [PropertyList.one](PropertyList.one) barring the fact that it
returns the value of the underlying type of the list content instead of the item itself.

**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  

| Param | Type |
| --- | --- |
| key | <code>String</code> &#124; <code>function</code> | 

<a name="PropertyList+each"></a>

### headerList.each()
Iterate on each item of this list

**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  
<a name="PropertyList+filter"></a>

### headerList.filter(rule)
**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  

| Param | Type |
| --- | --- |
| rule | <code>function</code> | 

<a name="PropertyList+find"></a>

### headerList.find(rule, [context]) ⇒ <code>[Item](#Item)</code> &#124; <code>[ItemGroup](#ItemGroup)</code>
Find an item within the item group

**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  

| Param | Type |
| --- | --- |
| rule | <code>function</code> | 
| [context] | <code>Object</code> | 

<a name="PropertyList+map"></a>

### headerList.map(iterator, context)
Iterates over the property list.

**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  

| Param | Type | Description |
| --- | --- | --- |
| iterator | <code>function</code> | Function to call on each item. |
| context |  | Optional context, defaults to the PropertyList itself. |

<a name="PropertyList+count"></a>

### headerList.count() ⇒ <code>Number</code>
Returns the length of the PropertyList

**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  
<a name="PropertyList+idx"></a>

### headerList.idx(index) ⇒ <code>PropertyList.Type</code>
Get a member of this list by it's index

**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  

| Param | Type |
| --- | --- |
| index | <code>Number</code> | 

<a name="PropertyList+indexOf"></a>

### headerList.indexOf(item) ⇒ <code>Number</code>
Find the index of an item in this list

**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  

| Param | Type |
| --- | --- |
| item | <code>String</code> &#124; <code>Object</code> | 

<a name="PropertyList+has"></a>

### headerList.has(item) ⇒ <code>Boolean</code>
Check whether an item exists in this list

**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  

| Param | Type |
| --- | --- |
| item | <code>String</code> &#124; <code>PropertyList.Type</code> | 

<a name="PropertyList+eachParent"></a>

### headerList.eachParent(iterator, [context])
Iterates over all parents of the property list

**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  

| Param | Type |
| --- | --- |
| iterator | <code>function</code> | 
| [context] | <code>Object</code> | 

<a name="PropertyList+toObject"></a>

### headerList.toObject() ⇒ <code>Object</code>
Converts a list of Properties into an object where key is `_postman_propertyIndexKey` and value is determined
by the `valueOf` function

**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  
<a name="PropertyList+toString"></a>

### headerList.toString() ⇒ <code>String</code>
Adds ability to convert a list to a string provided it's underlying format has unparse function defined

**Kind**: instance method of <code>[HeaderList](#HeaderList)</code>  
<a name="HeaderList.isHeaderList"></a>

### HeaderList.isHeaderList(obj) ⇒ <code>Boolean</code>
Checks if the given object is a HeaderList

**Kind**: static method of <code>[HeaderList](#HeaderList)</code>  

| Param | Type |
| --- | --- |
| obj | <code>\*</code> | 

<a name="Header"></a>

## Header ⇐ <code>[Property](#Property)</code>
**Kind**: global class  
**Extends:** <code>[Property](#Property)</code>  

* [Header](#Header) ⇐ <code>[Property](#Property)</code>
    * [new Header([value], [name])](#new_Header_new)
    * _instance_
        * [.key](#Header+key) : <code>String</code>
        * [.value](#Header+value) : <code>String</code>
        * [.id](#Property+id) : <code>String</code>
        * [.name](#Property+name) : <code>String</code>
        * [.disabled](#Property+disabled) : <code>Boolean</code>
        * [.description](#PropertyBase+description) : <code>[Description](#Description)</code>
        * [.toString()](#Header+toString) ⇒ <code>String</code>
        * [.valueOf()](#Header+valueOf) ⇒ <code>String</code>
        * [.update(options)](#Header+update)
        * [.describe(content, [type])](#Property+describe)
        * [.forEachParent([options], iterator)](#PropertyBase+forEachParent)
        * [.findInParents(property)](#PropertyBase+findInParents)
        * [.toJSON()](#PropertyBase+toJSON)
        * [.meta()](#PropertyBase+meta) ⇒ <code>\*</code>
        * [.parent()](#PropertyBase+parent) ⇒ <code>\*</code> &#124; <code>undefined</code>
    * _static_
        * [.parse(headerString)](#Header.parse) ⇒ <code>Array</code>
        * [.parseSingle(header)](#Header.parseSingle) ⇒ <code>Object</code>
        * [.unparse(headers, [separator])](#Header.unparse) ⇒ <code>string</code>
        * [.unparseSingle(header)](#Header.unparseSingle) ⇒ <code>String</code>
        * [.isHeader(obj)](#Header.isHeader) ⇒ <code>Boolean</code>
        * [.create([value], [name])](#Header.create) ⇒ <code>[Header](#Header)</code>
    * _inner_
        * [~definition](#Header..definition)

<a name="new_Header_new"></a>

### new Header([value], [name])
Represents an HTTP header, for requests or for responses.


| Param | Type | Description |
| --- | --- | --- |
| [value] | <code>[definition](#Header..definition)</code> &#124; <code>String</code> | Pass the header definition as an object or the value of the header. If the value is passed as a string, it should either be in `name:value` format or the second "name" parameter should be used to pass the name as string |
| [name] | <code>String</code> | optional override the header name or use when the first parameter is the header value as string. |

**Example** *(Parse a string of headers into an array of Header objects)*  
```js
var Header = require('postman-collection').Header,
    headerString = 'Content-Type: application/json\nUser-Agent: MyClientLibrary/2.0\n';

var rawHeaders = Header.parse(headerString);
console.log(rawHeaders); // [{ 'Content-Type': 'application/json', 'User-Agent': 'MyClientLibrary/2.0' }]

var headers = rawHeaders.map(function (h) {
    return new Header(h);
});

assert headerString === Header.unparse(headers);
```
<a name="Header+key"></a>

### header.key : <code>String</code>
The header Key

**Kind**: instance property of <code>[Header](#Header)</code>  
<a name="Header+value"></a>

### header.value : <code>String</code>
The header value

**Kind**: instance property of <code>[Header](#Header)</code>  
<a name="Property+id"></a>

### header.id : <code>String</code>
The `id` of the property is a unique string that identifies this property and can be used to refer to
this property from relevant other places. It is a good practice to define the id or let the system
auto generate a UUID if one is not defined for properties that require an `id`.

**Kind**: instance property of <code>[Header](#Header)</code>  
**Note**: The property can also be present in the `postman_id` meta in case it is not specified in the
object. An auto-generated property is used wherever one is not specified  
<a name="Property+name"></a>

### header.name : <code>String</code>
A property can have a distinctive and human-readable name. This is to be used to display the name of the
property within Postman, Newman or other runtimes that consume collection. In certain cases, the absence
of name might cause the runtime to use the `id` as a fallback.

**Kind**: instance property of <code>[Header](#Header)</code>  
<a name="Property+disabled"></a>

### header.disabled : <code>Boolean</code>
This (optional) flag denotes whether this property is disabled or not. Usually, this is helpful when a
property is part of a [PropertyList](#PropertyList). For example, in a PropertyList of [Header](#Header)s, the ones
that are disabled can be filtered out and not processed.

**Kind**: instance property of <code>[Header](#Header)</code>  
**Overrides:** <code>[disabled](#Property+disabled)</code>  
**Optional**:   
<a name="PropertyBase+description"></a>

### header.description : <code>[Description](#Description)</code>
The `description` property holds the detailed documentation of any property. The description can be written
in plain text, html or markdown as mentioned in [format](#Description.format) enumeration. It is recommended
that this property be updated using the [describe](#describe) function.

**Kind**: instance property of <code>[Header](#Header)</code>  
**See**: Property#describe  
**Example** *(Accessing descriptions of all root items in a collection)*  
```js
var fs = require('fs'), // needed to read JSON file from disk
    Collection = require('postman-collection').Collection,
    myCollection;

// Load a collection to memory from a JSON file on disk (say, sample-collection.json)
myCollection = new Collection(JSON.stringify(fs.readFileSync('sample-collection.json').toString()));

// Log the description of all root items
myCollection.item.all().forEach(function (item) {
    console.log(item.name || 'Untitled Item');
    item.description && console.log(item.description.toString());
});
```
<a name="Header+toString"></a>

### header.toString() ⇒ <code>String</code>
Converts the header to a single header string

**Kind**: instance method of <code>[Header](#Header)</code>  
<a name="Header+valueOf"></a>

### header.valueOf() ⇒ <code>String</code>
Return the value of this header

**Kind**: instance method of <code>[Header](#Header)</code>  
<a name="Header+update"></a>

### header.update(options)
Assigns the given properties to the Header

**Kind**: instance method of <code>[Header](#Header)</code>  

| Param |
| --- |
| options | 

<a name="Property+describe"></a>

### header.describe(content, [type])
This function allows to describe the property for the purpose of detailed identification or documentation
generation. This function sets or updates the `description` child-property of this property.

**Kind**: instance method of <code>[Header](#Header)</code>  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| content | <code>String</code> |  | The content of the description can be provided here as a string. Note that it is expected that if the content is formatted in any other way than simple text, it should be specified in the subsequent `type` parameter. |
| [type] | <code>String</code> | <code>&quot;text/plain&quot;</code> | The type of the content can be one of the values mentioned in [format](#Description.format) enumeration - namely `text/plain`, `text/markdown` or `text/html`. |

**Example** *(Add a description to an instance of Collection)*  
```js
 var Collection = require('postman-collection').Collection,
    mycollection;

// create a blank collection
myCollection = new Collection();
myCollection.describe('Hey! This is a cool collection.');

console.log(myCollection.description.toString()); // read the description
```
<a name="PropertyBase+forEachParent"></a>

### header.forEachParent([options], iterator)
Invokes the given iterator for every parent in the parent chain of the given element.

**Kind**: instance method of <code>[Header](#Header)</code>  
**Todo**

- [ ] Cache the results


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [options] | <code>Object</code> &#124; <code>Boolean</code> | <code>{}</code> | A set of options for the parent chain traversal. |
| [options.withRoot] | <code>Boolean</code> | <code>false</code> | Set to true to include the collection object as well. |
| iterator | <code>function</code> |  | The function to call for every parent in the ancestry chain. |

<a name="PropertyBase+findInParents"></a>

### header.findInParents(property)
Tries to find the given property locally, and then proceeds to lookup in each parent,
going up the chain as necessary.

**Kind**: instance method of <code>[Header](#Header)</code>  

| Param | Type |
| --- | --- |
| property | <code>String</code> | 

<a name="PropertyBase+toJSON"></a>

### header.toJSON()
Returns the JSON representation of a property, which conforms to the way it is defined in a collection.
You can use this method to get the instantaneous representation of any property, including a [Collection](#Collection).

**Kind**: instance method of <code>[Header](#Header)</code>  
<a name="PropertyBase+meta"></a>

### header.meta() ⇒ <code>\*</code>
Returns the meta keys associated with the property

**Kind**: instance method of <code>[Header](#Header)</code>  
<a name="PropertyBase+parent"></a>

### header.parent() ⇒ <code>\*</code> &#124; <code>undefined</code>
Returns the parent of item

**Kind**: instance method of <code>[Header](#Header)</code>  
<a name="Header.parse"></a>

### Header.parse(headerString) ⇒ <code>Array</code>
Parses a multi line header string into an array of [definition](#Header..definition).

**Kind**: static method of <code>[Header](#Header)</code>  

| Param |
| --- |
| headerString | 

<a name="Header.parseSingle"></a>

### Header.parseSingle(header) ⇒ <code>Object</code>
Parses a single Header.

**Kind**: static method of <code>[Header](#Header)</code>  

| Param | Type |
| --- | --- |
| header | <code>String</code> | 

<a name="Header.unparse"></a>

### Header.unparse(headers, [separator]) ⇒ <code>string</code>
Stringifies an Array or [PropertyList](#PropertyList) of Headers into a single string.

**Kind**: static method of <code>[Header](#Header)</code>  

| Param | Type | Description |
| --- | --- | --- |
| headers | <code>Array</code> &#124; <code>[PropertyList.&lt;Header&gt;](#Header)</code> |  |
| [separator] | <code>String</code> | Specify a string for separating each header, by default, '\n', but sometimes, it might be more useful to use a carriage return ('\r\n') |

<a name="Header.unparseSingle"></a>

### Header.unparseSingle(header) ⇒ <code>String</code>
Unparses a single Header.

**Kind**: static method of <code>[Header](#Header)</code>  

| Param | Type |
| --- | --- |
| header | <code>String</code> | 

<a name="Header.isHeader"></a>

### Header.isHeader(obj) ⇒ <code>Boolean</code>
Check whether an object is an instance of PostmanHeader.

**Kind**: static method of <code>[Header](#Header)</code>  

| Param | Type |
| --- | --- |
| obj | <code>\*</code> | 

<a name="Header.create"></a>

### Header.create([value], [name]) ⇒ <code>[Header](#Header)</code>
Create a new header instance

**Kind**: static method of <code>[Header](#Header)</code>  

| Param | Type | Description |
| --- | --- | --- |
| [value] | <code>[definition](#Header..definition)</code> &#124; <code>String</code> | Pass the header definition as an object or the value of the header. If the value is passed as a string, it should either be in `name:value` format or the second "name" parameter should be used to pass the name as string |
| [name] | <code>String</code> | optional override the header name or use when the first parameter is the header value as string. |

<a name="Header..definition"></a>

### Header~definition
**Kind**: inner typedef of <code>[Header](#Header)</code>  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| key | <code>String</code> | The Header name (e.g: 'Content-Type') |
| value | <code>String</code> | The value of the header. |

**Example**  
```js
Create a header
var Header = require('postman-collection').Header,
    header = new Header({
        key: 'Content-Type',
        value: 'application/xml'
    });

console.log(header.toString()) // prints the string representation of the Header.
```
<a name="ItemGroup"></a>

## ItemGroup ⇐ <code>[Property](#Property)</code>
**Kind**: global class  
**Extends:** <code>[Property](#Property)</code>  

* [ItemGroup](#ItemGroup) ⇐ <code>[Property](#Property)</code>
    * [new ItemGroup([definition])](#new_ItemGroup_new)
    * _instance_
        * [.items](#ItemGroup+items) : <code>PropertyList.&lt;(Item\|ItemGroup)&gt;</code>
        * [.auth](#ItemGroup+auth) : <code>[RequestAuth](#RequestAuth)</code>
        * [.id](#Property+id) : <code>String</code>
        * [.name](#Property+name) : <code>String</code>
        * [.disabled](#Property+disabled) : <code>Boolean</code>
        * [.description](#PropertyBase+description) : <code>[Description](#Description)</code>
        * [.describe(content, [type])](#Property+describe)
        * [.forEachParent([options], iterator)](#PropertyBase+forEachParent)
        * [.findInParents(property)](#PropertyBase+findInParents)
        * [.toJSON()](#PropertyBase+toJSON)
        * [.meta()](#PropertyBase+meta) ⇒ <code>\*</code>
        * [.parent()](#PropertyBase+parent) ⇒ <code>\*</code> &#124; <code>undefined</code>
    * _static_
        * [.isItemGroup(obj)](#ItemGroup.isItemGroup) ⇒ <code>Boolean</code>
    * _inner_
        * [~definition](#ItemGroup..definition)

<a name="new_ItemGroup_new"></a>

### new ItemGroup([definition])
An ItemGroup represents a composite list of [Item](#Item) or ItemGroup. In terms of Postman App, ItemGroup
represents a "Folder". This allows one to group Items into subsets that can have their own meaning. An
ItemGroup also allows one to define a subset of common properties to be applied to each Item within it. For
example, a `test` event defined on an ItemGroup is executed while testing any Item that belongs to that group.
Similarly, ItemGroups can have a common {@RequestAuth} defined so that every [Request](#Request), when processed,
requires to be authenticated using the `auth` defined in the group.

Essentially, [Collection](#Collection) too is a special type of ItemGroup ;-).


| Param | Type | Description |
| --- | --- | --- |
| [definition] | <code>[definition](#ItemGroup..definition)</code> | While creating a new instance of ItemGroup, one can provide the initial configuration of the item group with the requests it contains, the authentication applied to all requests, events that the requests responds to, etc. |

**Example** *(Add a new ItemGroup to a collection instance)*  
```js
var Collection = require('postman-collection').Collection,
    ItemGroup = require('postman-collection').ItemGroup,
    myCollection;

myCollection = new Collection(); // create an empty collection
myCollection.add(new ItemGroup({ // add a folder called "blank folder"
    "name": "This is a blank folder"
}));
```
<a name="ItemGroup+items"></a>

### itemGroup.items : <code>PropertyList.&lt;(Item\|ItemGroup)&gt;</code>
This is a [PropertyList](#PropertyList) that holds the list of [Item](#Item)s or [ItemGroup](#ItemGroup)s belonging to a
[Collection](#Collection) or to an [ItemGroup](#ItemGroup). Operation on an individual item in this list can be
performed using various functions available to a [PropertyList](#PropertyList).

**Kind**: instance property of <code>[ItemGroup](#ItemGroup)</code>  
**Example** *(Fetch empty ItemGroups in a list loaded from a file)*  
```js
var fs = require('fs'), // needed to read JSON file from disk
    Collection = require('postman-collection').Collection,
    myCollection,
    emptyGroups;
// Load a collection to memory from a JSON file on disk (say, sample-collection.json)
myCollection = new Collection(JSON.stringify(fs.readFileSync('sample-collection.json').toString()));

// Filter items in Collection root that is an empty ItemGroup
emptyGroups = myCollection.items.filter(function (item) {
    return item && item.items && (item.items.count() === 0);
});

// Log the emptyGroups array to check it's contents
console.log(emptyGroups);
```
<a name="ItemGroup+auth"></a>

### itemGroup.auth : <code>[RequestAuth](#RequestAuth)</code>
One can define the default authentication method required for every item that belongs to this list.
Individual [Request](#Request)s can override this in their own definitions. More on how to define an
authentication method is outlined in the [RequestAuth](#RequestAuth) property.

**Kind**: instance property of <code>[ItemGroup](#ItemGroup)</code>  
**Example** *(Define an entire ItemGroup (folder) or Collection to follow Basic Auth)*  
```js
var fs = require('fs'),
    Collection = require('postman-collection').Collection,
    RequestAuth = require('postman-collection').RequestAuth,
    mycollection;

// Create a collection having two requests
myCollection = new Collection();
myCollection.items.add([
    { name: 'GET Request', request: 'https://postman-echo.com/get?auth=basic' },
    { name: 'PUT Request', request: 'https://postman-echo.com/put?auth=basic' }
]);

// Add basic auth to the Collection, to be applied on all requests.
myCollection.auth = new RequestAuth({
    type: 'basic',
    username: 'postman',
    password: 'password'
});
```
<a name="Property+id"></a>

### itemGroup.id : <code>String</code>
The `id` of the property is a unique string that identifies this property and can be used to refer to
this property from relevant other places. It is a good practice to define the id or let the system
auto generate a UUID if one is not defined for properties that require an `id`.

**Kind**: instance property of <code>[ItemGroup](#ItemGroup)</code>  
**Note**: The property can also be present in the `postman_id` meta in case it is not specified in the
object. An auto-generated property is used wherever one is not specified  
<a name="Property+name"></a>

### itemGroup.name : <code>String</code>
A property can have a distinctive and human-readable name. This is to be used to display the name of the
property within Postman, Newman or other runtimes that consume collection. In certain cases, the absence
of name might cause the runtime to use the `id` as a fallback.

**Kind**: instance property of <code>[ItemGroup](#ItemGroup)</code>  
<a name="Property+disabled"></a>

### itemGroup.disabled : <code>Boolean</code>
This (optional) flag denotes whether this property is disabled or not. Usually, this is helpful when a
property is part of a [PropertyList](#PropertyList). For example, in a PropertyList of [Header](#Header)s, the ones
that are disabled can be filtered out and not processed.

**Kind**: instance property of <code>[ItemGroup](#ItemGroup)</code>  
**Optional**:   
<a name="PropertyBase+description"></a>

### itemGroup.description : <code>[Description](#Description)</code>
The `description` property holds the detailed documentation of any property. The description can be written
in plain text, html or markdown as mentioned in [format](#Description.format) enumeration. It is recommended
that this property be updated using the [describe](#describe) function.

**Kind**: instance property of <code>[ItemGroup](#ItemGroup)</code>  
**See**: Property#describe  
**Example** *(Accessing descriptions of all root items in a collection)*  
```js
var fs = require('fs'), // needed to read JSON file from disk
    Collection = require('postman-collection').Collection,
    myCollection;

// Load a collection to memory from a JSON file on disk (say, sample-collection.json)
myCollection = new Collection(JSON.stringify(fs.readFileSync('sample-collection.json').toString()));

// Log the description of all root items
myCollection.item.all().forEach(function (item) {
    console.log(item.name || 'Untitled Item');
    item.description && console.log(item.description.toString());
});
```
<a name="Property+describe"></a>

### itemGroup.describe(content, [type])
This function allows to describe the property for the purpose of detailed identification or documentation
generation. This function sets or updates the `description` child-property of this property.

**Kind**: instance method of <code>[ItemGroup](#ItemGroup)</code>  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| content | <code>String</code> |  | The content of the description can be provided here as a string. Note that it is expected that if the content is formatted in any other way than simple text, it should be specified in the subsequent `type` parameter. |
| [type] | <code>String</code> | <code>&quot;text/plain&quot;</code> | The type of the content can be one of the values mentioned in [format](#Description.format) enumeration - namely `text/plain`, `text/markdown` or `text/html`. |

**Example** *(Add a description to an instance of Collection)*  
```js
 var Collection = require('postman-collection').Collection,
    mycollection;

// create a blank collection
myCollection = new Collection();
myCollection.describe('Hey! This is a cool collection.');

console.log(myCollection.description.toString()); // read the description
```
<a name="PropertyBase+forEachParent"></a>

### itemGroup.forEachParent([options], iterator)
Invokes the given iterator for every parent in the parent chain of the given element.

**Kind**: instance method of <code>[ItemGroup](#ItemGroup)</code>  
**Todo**

- [ ] Cache the results


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [options] | <code>Object</code> &#124; <code>Boolean</code> | <code>{}</code> | A set of options for the parent chain traversal. |
| [options.withRoot] | <code>Boolean</code> | <code>false</code> | Set to true to include the collection object as well. |
| iterator | <code>function</code> |  | The function to call for every parent in the ancestry chain. |

<a name="PropertyBase+findInParents"></a>

### itemGroup.findInParents(property)
Tries to find the given property locally, and then proceeds to lookup in each parent,
going up the chain as necessary.

**Kind**: instance method of <code>[ItemGroup](#ItemGroup)</code>  

| Param | Type |
| --- | --- |
| property | <code>String</code> | 

<a name="PropertyBase+toJSON"></a>

### itemGroup.toJSON()
Returns the JSON representation of a property, which conforms to the way it is defined in a collection.
You can use this method to get the instantaneous representation of any property, including a [Collection](#Collection).

**Kind**: instance method of <code>[ItemGroup](#ItemGroup)</code>  
<a name="PropertyBase+meta"></a>

### itemGroup.meta() ⇒ <code>\*</code>
Returns the meta keys associated with the property

**Kind**: instance method of <code>[ItemGroup](#ItemGroup)</code>  
<a name="PropertyBase+parent"></a>

### itemGroup.parent() ⇒ <code>\*</code> &#124; <code>undefined</code>
Returns the parent of item

**Kind**: instance method of <code>[ItemGroup](#ItemGroup)</code>  
<a name="ItemGroup.isItemGroup"></a>

### ItemGroup.isItemGroup(obj) ⇒ <code>Boolean</code>
Check whether an object is an instance of [ItemGroup](#ItemGroup).

**Kind**: static method of <code>[ItemGroup](#ItemGroup)</code>  

| Param | Type |
| --- | --- |
| obj | <code>\*</code> | 

<a name="ItemGroup..definition"></a>

### ItemGroup~definition
The following defines the object (or JSON) structure that one can pass to the ItemGroup while creating a new
ItemGroup instance. This is also the object structure returned when `.toJSON()` is called on an ItemGroup instance.

**Kind**: inner typedef of <code>[ItemGroup](#ItemGroup)</code>  
**Properties**

| Name | Type |
| --- | --- |
| item | <code>Array.&lt;(ItemGroup~definition\|Item~definition)&gt;</code> | 
| auth | <code>[Array.&lt;definition&gt;](#RequestAuth..definition)</code> | 
| event | <code>[Array.&lt;definition&gt;](#Event..definition)</code> | 

**Example**  
```js
{
    "name": "Echo Get Requests",
    "id": "echo-get-requests",
    "item": [{
        "request": "https://postman-echo.com/get"
    }, {
        "request": "https://postman-echo.com/headers"
    }],
    "auth": {
        "type": "basic",
        "basic": {
            "username": "jean",
            "password": "{{somethingsecret}}"
        }
    },
    "event": [{
        "listen": "prerequest",
        "script: {
            "type": "text/javascript",
            "exec": "console.log(new Date())"
        }
    }]
}
```
<a name="Item"></a>

## Item ⇐ <code>[Property](#Property)</code>
**Kind**: global class  
**Extends:** <code>[Property](#Property)</code>  

* [Item](#Item) ⇐ <code>[Property](#Property)</code>
    * [new Item([definition])](#new_Item_new)
    * _instance_
        * [.request](#Item+request) : <code>[Request](#Request)</code>
        * [.responses](#Item+responses) : <code>[PropertyList.&lt;Response&gt;](#Response)</code>
        * [.events](#Item+events) : <code>[EventList](#EventList)</code>
        * [.id](#Property+id) : <code>String</code>
        * [.name](#Property+name) : <code>String</code>
        * [.disabled](#Property+disabled) : <code>Boolean</code>
        * [.description](#PropertyBase+description) : <code>[Description](#Description)</code>
        * [.getAuth()](#Item+getAuth)
        * [.getEvents(name)](#Item+getEvents) ⇒ <code>[Array.&lt;Event&gt;](#Event)</code>
        * [.describe(content, [type])](#Property+describe)
        * [.forEachParent([options], iterator)](#PropertyBase+forEachParent)
        * [.findInParents(property)](#PropertyBase+findInParents)
        * [.toJSON()](#PropertyBase+toJSON)
        * [.meta()](#PropertyBase+meta) ⇒ <code>\*</code>
        * [.parent()](#PropertyBase+parent) ⇒ <code>\*</code> &#124; <code>undefined</code>
    * _static_
        * [.isItem(obj)](#Item.isItem) ⇒ <code>Boolean</code>
    * _inner_
        * [~definition](#Item..definition)

<a name="new_Item_new"></a>

### new Item([definition])
A Postman Collection Item that holds your request definition, responses and other stuff. An Item essentially is
a HTTP request definition along with the sample responses and test scripts clubbed together. One or more of these
items can be grouped together and placed in an [ItemGroup](#ItemGroup) and as such forms a [Collection](#Collection) of
requests.


| Param | Type | Description |
| --- | --- | --- |
| [definition] | <code>[definition](#Item..definition)</code> | While creating a new instance of Item, one can provide the initial configuration of the item with the the request it sends, the expected sample responses, tests, etc |

**Example** *(Add a new Item to a folder in a collection instance)*  
```js
var Collection = require('postman-collection').Collection,
    Item = require('postman-collection').Item,
    myCollection;

myCollection = new Collection({
    "item": [{
        "id": "my-folder-1",
        "name": "The solo folder in this collection",
        "item": [] // blank array indicates this is a folder
    }]
}); // create a collection with an empty folder
// add a request to "my-folder-1" that sends a GET request
myCollection.items.one("my-folder-1").add(new Item({
    "name": "Send a GET request",
    "id": "my-get-request"
    "request": {
        "url": 'https://postman-echo.com/get",
        "method": "GET"
    }
}));
```
<a name="Item+request"></a>

### item.request : <code>[Request](#Request)</code>
The instance of the [Request](#Request) object inside an Item defines the HTTP request that is supposed to be
sent. It further contains the request method, url, request body, etc.

**Kind**: instance property of <code>[Item](#Item)</code>  
<a name="Item+responses"></a>

### item.responses : <code>[PropertyList.&lt;Response&gt;](#Response)</code>
An Item also contains a list of sample responses that is expected when the request defined in the item is
executed. The sample responses are useful in elaborating API usage and is also useful for other
integrations that use the sample responses to do something - say a mock service.

**Kind**: instance property of <code>[Item](#Item)</code>  
<a name="Item+events"></a>

### item.events : <code>[EventList](#EventList)</code>
Events are a set of of [Script](#Script)s that are executed when certain activities are triggered on an
Item. For example, on defining an event that listens to the "test" event, would cause the associated
script of the event to be executed when the test runs.

**Kind**: instance property of <code>[Item](#Item)</code>  
**Example** *(Add a script to be executed on &quot;prerequest&quot; event)*  
```js
var Collection = require('postman-collection').Collection,
    Item = require('postman-collection').Item,
    myCollection;

myCollection = new Collection({
    "item": [{
        "name": "Send a GET request",
        "id": "my-get-request"
        "request": {
            "url": 'https://postman-echo.com/get",
            "method": "GET"
        }
    }]
}); // create a collection with one request

// add a pre-request script to the event list
myCollection.items.one('my-get-request').events.add({
    "listen": "prerequest",
    "script": {
        "type": "text/javascript",
        "exec": "console.log(new Date())"
    }
});
```
<a name="Property+id"></a>

### item.id : <code>String</code>
The `id` of the property is a unique string that identifies this property and can be used to refer to
this property from relevant other places. It is a good practice to define the id or let the system
auto generate a UUID if one is not defined for properties that require an `id`.

**Kind**: instance property of <code>[Item](#Item)</code>  
**Note**: The property can also be present in the `postman_id` meta in case it is not specified in the
object. An auto-generated property is used wherever one is not specified  
<a name="Property+name"></a>

### item.name : <code>String</code>
A property can have a distinctive and human-readable name. This is to be used to display the name of the
property within Postman, Newman or other runtimes that consume collection. In certain cases, the absence
of name might cause the runtime to use the `id` as a fallback.

**Kind**: instance property of <code>[Item](#Item)</code>  
<a name="Property+disabled"></a>

### item.disabled : <code>Boolean</code>
This (optional) flag denotes whether this property is disabled or not. Usually, this is helpful when a
property is part of a [PropertyList](#PropertyList). For example, in a PropertyList of [Header](#Header)s, the ones
that are disabled can be filtered out and not processed.

**Kind**: instance property of <code>[Item](#Item)</code>  
**Optional**:   
<a name="PropertyBase+description"></a>

### item.description : <code>[Description](#Description)</code>
The `description` property holds the detailed documentation of any property. The description can be written
in plain text, html or markdown as mentioned in [format](#Description.format) enumeration. It is recommended
that this property be updated using the [describe](#describe) function.

**Kind**: instance property of <code>[Item](#Item)</code>  
**See**: Property#describe  
**Example** *(Accessing descriptions of all root items in a collection)*  
```js
var fs = require('fs'), // needed to read JSON file from disk
    Collection = require('postman-collection').Collection,
    myCollection;

// Load a collection to memory from a JSON file on disk (say, sample-collection.json)
myCollection = new Collection(JSON.stringify(fs.readFileSync('sample-collection.json').toString()));

// Log the description of all root items
myCollection.item.all().forEach(function (item) {
    console.log(item.name || 'Untitled Item');
    item.description && console.log(item.description.toString());
});
```
<a name="Item+getAuth"></a>

### item.getAuth()
Fetches applicable AuthType from the current item.

returns {RequestAuthBase|undefined}

**Kind**: instance method of <code>[Item](#Item)</code>  
<a name="Item+getEvents"></a>

### item.getEvents(name) ⇒ <code>[Array.&lt;Event&gt;](#Event)</code>
Returns [Event](#Event)s corresponding to a particular event name. If no name is given, returns all events. This
is useful when you want to trigger all associated scripts for an event.

**Kind**: instance method of <code>[Item](#Item)</code>  
**Draft**:   
**Todo**

- [ ] decide appropriate verb names based on the fact that it gets events for a specific listener name


| Param | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | one of the available event types such as `test`, `prerequest`, `postrequest`, etc. |

**Example** *(Get all events for an item and evaluate their scripts)*  
```js
var fs = require('fs'), // needed to read JSON file from disk
    Collection = require('postman-collection').Collection,
    myCollection;

// Load a collection to memory from a JSON file on disk (say, sample-collection.json)
myCollection = new Collection(JSON.stringify(fs.readFileSync('sample-collection.json').toString()));

// assuming the collection has a request called "my-request-1" in root, we get it's test events
myCollection.items.one("my-request-1").getEvents("test").forEach(function (event) {
    event.script && eval(event.script.toSource());
});
```
<a name="Property+describe"></a>

### item.describe(content, [type])
This function allows to describe the property for the purpose of detailed identification or documentation
generation. This function sets or updates the `description` child-property of this property.

**Kind**: instance method of <code>[Item](#Item)</code>  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| content | <code>String</code> |  | The content of the description can be provided here as a string. Note that it is expected that if the content is formatted in any other way than simple text, it should be specified in the subsequent `type` parameter. |
| [type] | <code>String</code> | <code>&quot;text/plain&quot;</code> | The type of the content can be one of the values mentioned in [format](#Description.format) enumeration - namely `text/plain`, `text/markdown` or `text/html`. |

**Example** *(Add a description to an instance of Collection)*  
```js
 var Collection = require('postman-collection').Collection,
    mycollection;

// create a blank collection
myCollection = new Collection();
myCollection.describe('Hey! This is a cool collection.');

console.log(myCollection.description.toString()); // read the description
```
<a name="PropertyBase+forEachParent"></a>

### item.forEachParent([options], iterator)
Invokes the given iterator for every parent in the parent chain of the given element.

**Kind**: instance method of <code>[Item](#Item)</code>  
**Todo**

- [ ] Cache the results


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [options] | <code>Object</code> &#124; <code>Boolean</code> | <code>{}</code> | A set of options for the parent chain traversal. |
| [options.withRoot] | <code>Boolean</code> | <code>false</code> | Set to true to include the collection object as well. |
| iterator | <code>function</code> |  | The function to call for every parent in the ancestry chain. |

<a name="PropertyBase+findInParents"></a>

### item.findInParents(property)
Tries to find the given property locally, and then proceeds to lookup in each parent,
going up the chain as necessary.

**Kind**: instance method of <code>[Item](#Item)</code>  

| Param | Type |
| --- | --- |
| property | <code>String</code> | 

<a name="PropertyBase+toJSON"></a>

### item.toJSON()
Returns the JSON representation of a property, which conforms to the way it is defined in a collection.
You can use this method to get the instantaneous representation of any property, including a [Collection](#Collection).

**Kind**: instance method of <code>[Item](#Item)</code>  
<a name="PropertyBase+meta"></a>

### item.meta() ⇒ <code>\*</code>
Returns the meta keys associated with the property

**Kind**: instance method of <code>[Item](#Item)</code>  
<a name="PropertyBase+parent"></a>

### item.parent() ⇒ <code>\*</code> &#124; <code>undefined</code>
Returns the parent of item

**Kind**: instance method of <code>[Item](#Item)</code>  
<a name="Item.isItem"></a>

### Item.isItem(obj) ⇒ <code>Boolean</code>
Check whether an object is an instance of PostmanItem.

**Kind**: static method of <code>[Item](#Item)</code>  

| Param | Type |
| --- | --- |
| obj | <code>\*</code> | 

<a name="Item..definition"></a>

### Item~definition
The following defines the object (or JSON) structure that one can pass to the Item while creating a new Item
instance. This is also the object structure returned when `.toJSON()` is called on an Item instance.

**Kind**: inner typedef of <code>[Item](#Item)</code>  
**Todo**

- [ ] add response and event to example

**Properties**

| Name | Type | Description |
| --- | --- | --- |
| request | <code>[definition](#Request..definition)</code> | A request represents an HTTP request. If a string, the string is assumed to be the request URL and the method is assumed to be 'GET'. |
| responses | <code>[Array.&lt;definition&gt;](#Response..definition)</code> | Sample responses for this request can be stored along with the item definition. |
| events | <code>[Array.&lt;definition&gt;](#Event..definition)</code> | Postman allows you to configure scripts to run when specific events occur. These scripts are stored here, and can be referenced in the collection by their id. |

**Example**  
```js
{
    "name": "Get Headers from Echo",
    "id": "my-request-1",
    "description": "Makes a GET call to echo service and returns the client headers that were sent",

    "request": {
        "url": "https://postman-echo.com/headers",
        "method": "GET"
    }
}
```
<a name="PropertyList"></a>

## PropertyList
**Kind**: global class  
**Todo**

- [ ] - document stuff


* [PropertyList](#PropertyList)
    * _instance_
        * [.insert(item, [before])](#PropertyList+insert)
        * [.insertAfter(item, [after])](#PropertyList+insertAfter)
        * [.append(item)](#PropertyList+append)
        * [.prepend(item)](#PropertyList+prepend)
        * [.add(item)](#PropertyList+add)
        * [.remove(predicate, context)](#PropertyList+remove)
        * [.clear()](#PropertyList+clear)
        * [.populate(items)](#PropertyList+populate)
        * [.repopulate(items)](#PropertyList+repopulate)
        * [.all()](#PropertyList+all) ⇒ <code>Object</code>
        * [.one(id)](#PropertyList+one) ⇒ <code>PropertyList.Type</code>
        * [.get(key)](#PropertyList+get) ⇒ <code>PropertyList.Type</code>
        * [.each()](#PropertyList+each)
        * [.filter(rule)](#PropertyList+filter)
        * [.find(rule, [context])](#PropertyList+find) ⇒ <code>[Item](#Item)</code> &#124; <code>[ItemGroup](#ItemGroup)</code>
        * [.map(iterator, context)](#PropertyList+map)
        * [.count()](#PropertyList+count) ⇒ <code>Number</code>
        * [.idx(index)](#PropertyList+idx) ⇒ <code>PropertyList.Type</code>
        * [.indexOf(item)](#PropertyList+indexOf) ⇒ <code>Number</code>
        * [.has(item)](#PropertyList+has) ⇒ <code>Boolean</code>
        * [.eachParent(iterator, [context])](#PropertyList+eachParent)
        * [.toObject()](#PropertyList+toObject) ⇒ <code>Object</code>
        * [.toString()](#PropertyList+toString) ⇒ <code>String</code>
    * _static_
        * [.isPropertyList(obj)](#PropertyList.isPropertyList) ⇒ <code>Boolean</code>

<a name="PropertyList+insert"></a>

### propertyList.insert(item, [before])
Insert an element at the end of this list. When a reference member specified via second parameter is found, the
member is inserted at an index before the reference member.

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  

| Param | Type |
| --- | --- |
| item | <code>PropertyList.Type</code> | 
| [before] | <code>PropertyList.Type</code> &#124; <code>String</code> | 

<a name="PropertyList+insertAfter"></a>

### propertyList.insertAfter(item, [after])
Insert an element at the end of this list. When a reference member specified via second parameter is found, the
member is inserted at an index after the reference member.

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  

| Param | Type |
| --- | --- |
| item | <code>PropertyList.Type</code> | 
| [after] | <code>PropertyList.Type</code> &#124; <code>String</code> | 

<a name="PropertyList+append"></a>

### propertyList.append(item)
Adds or moves an item to the end of this list

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  

| Param | Type |
| --- | --- |
| item | <code>PropertyList.Type</code> | 

<a name="PropertyList+prepend"></a>

### propertyList.prepend(item)
Adds or moves an item to the beginning of this list

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  

| Param | Type |
| --- | --- |
| item | <code>PropertyList.Type</code> | 

<a name="PropertyList+add"></a>

### propertyList.add(item)
Add an item or item definition to this list

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  
**Todo**

- [ ] - remove item from original parent if already it has a parent
- validate that the original parent's constructor matches this parent's constructor


| Param | Type |
| --- | --- |
| item | <code>Object</code> &#124; <code>PropertyList.Type</code> | 

<a name="PropertyList+remove"></a>

### propertyList.remove(predicate, context)
Removes all elements from the PropertyList for which the predicate returns truthy.

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  

| Param | Type | Description |
| --- | --- | --- |
| predicate | <code>function</code> &#124; <code>String</code> &#124; <code>Type</code> |  |
| context | <code>Object</code> | Optional context to bind the predicate to. |

<a name="PropertyList+clear"></a>

### propertyList.clear()
Removes all items in the list

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  
<a name="PropertyList+populate"></a>

### propertyList.populate(items)
Load one or more items

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  

| Param | Type |
| --- | --- |
| items | <code>Object</code> &#124; <code>Array</code> | 

<a name="PropertyList+repopulate"></a>

### propertyList.repopulate(items)
Clears the list and adds new items.

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  

| Param | Type |
| --- | --- |
| items | <code>Object</code> &#124; <code>Array</code> | 

<a name="PropertyList+all"></a>

### propertyList.all() ⇒ <code>Object</code>
Returns a map of all items

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  
<a name="PropertyList+one"></a>

### propertyList.one(id) ⇒ <code>PropertyList.Type</code>
Get Item in this list by `ID` reference. If multiple values are allowed, the last value is returned.

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  

| Param | Type |
| --- | --- |
| id | <code>String</code> | 

<a name="PropertyList+get"></a>

### propertyList.get(key) ⇒ <code>PropertyList.Type</code>
Get the value of an item in this list. This is similar to [PropertyList.one](PropertyList.one) barring the fact that it
returns the value of the underlying type of the list content instead of the item itself.

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  

| Param | Type |
| --- | --- |
| key | <code>String</code> &#124; <code>function</code> | 

<a name="PropertyList+each"></a>

### propertyList.each()
Iterate on each item of this list

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  
<a name="PropertyList+filter"></a>

### propertyList.filter(rule)
**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  

| Param | Type |
| --- | --- |
| rule | <code>function</code> | 

<a name="PropertyList+find"></a>

### propertyList.find(rule, [context]) ⇒ <code>[Item](#Item)</code> &#124; <code>[ItemGroup](#ItemGroup)</code>
Find an item within the item group

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  

| Param | Type |
| --- | --- |
| rule | <code>function</code> | 
| [context] | <code>Object</code> | 

<a name="PropertyList+map"></a>

### propertyList.map(iterator, context)
Iterates over the property list.

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  

| Param | Type | Description |
| --- | --- | --- |
| iterator | <code>function</code> | Function to call on each item. |
| context |  | Optional context, defaults to the PropertyList itself. |

<a name="PropertyList+count"></a>

### propertyList.count() ⇒ <code>Number</code>
Returns the length of the PropertyList

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  
<a name="PropertyList+idx"></a>

### propertyList.idx(index) ⇒ <code>PropertyList.Type</code>
Get a member of this list by it's index

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  

| Param | Type |
| --- | --- |
| index | <code>Number</code> | 

<a name="PropertyList+indexOf"></a>

### propertyList.indexOf(item) ⇒ <code>Number</code>
Find the index of an item in this list

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  

| Param | Type |
| --- | --- |
| item | <code>String</code> &#124; <code>Object</code> | 

<a name="PropertyList+has"></a>

### propertyList.has(item) ⇒ <code>Boolean</code>
Check whether an item exists in this list

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  

| Param | Type |
| --- | --- |
| item | <code>String</code> &#124; <code>PropertyList.Type</code> | 

<a name="PropertyList+eachParent"></a>

### propertyList.eachParent(iterator, [context])
Iterates over all parents of the property list

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  

| Param | Type |
| --- | --- |
| iterator | <code>function</code> | 
| [context] | <code>Object</code> | 

<a name="PropertyList+toObject"></a>

### propertyList.toObject() ⇒ <code>Object</code>
Converts a list of Properties into an object where key is `_postman_propertyIndexKey` and value is determined
by the `valueOf` function

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  
<a name="PropertyList+toString"></a>

### propertyList.toString() ⇒ <code>String</code>
Adds ability to convert a list to a string provided it's underlying format has unparse function defined

**Kind**: instance method of <code>[PropertyList](#PropertyList)</code>  
<a name="PropertyList.isPropertyList"></a>

### PropertyList.isPropertyList(obj) ⇒ <code>Boolean</code>
Checks whether an object is a PropertyList

**Kind**: static method of <code>[PropertyList](#PropertyList)</code>  

| Param | Type |
| --- | --- |
| obj | <code>\*</code> | 

<a name="Property"></a>

## Property ⇐ <code>[PropertyBase](#new_PropertyBase_new)</code>
**Kind**: global class  
**Extends:** <code>[PropertyBase](#new_PropertyBase_new)</code>  
**See**: Property~definition  

* [Property](#Property) ⇐ <code>[PropertyBase](#new_PropertyBase_new)</code>
    * [new Property([definition])](#new_Property_new)
    * _instance_
        * [.id](#Property+id) : <code>String</code>
        * [.name](#Property+name) : <code>String</code>
        * [.disabled](#Property+disabled) : <code>Boolean</code>
        * [.description](#PropertyBase+description) : <code>[Description](#Description)</code>
        * [.describe(content, [type])](#Property+describe)
        * [.forEachParent([options], iterator)](#PropertyBase+forEachParent)
        * [.findInParents(property)](#PropertyBase+findInParents)
        * [.toJSON()](#PropertyBase+toJSON)
        * [.meta()](#PropertyBase+meta) ⇒ <code>\*</code>
        * [.parent()](#PropertyBase+parent) ⇒ <code>\*</code> &#124; <code>undefined</code>
    * _static_
        * [.replaceSubstitutions(str, variables)](#Property.replaceSubstitutions) ⇒ <code>String</code>
        * [.replaceSubstitutionsIn(obj, variables, [mutate])](#Property.replaceSubstitutionsIn) ⇒ <code>Object</code>
    * _inner_
        * [~definition](#Property..definition)

<a name="new_Property_new"></a>

### new Property([definition])
The Property class forms the base of all postman collection SDK elements. This is to be used only for SDK
development or to extend the SDK with additional functionalities. All SDK classes (constructors) that are
supposed to be identifyable (i.e. ones that can have a `name` and `id`) are derived from this class.

For more information on what is the structure of the `definition` the function parameter, have a look at
[definition](#Property..definition).

> This is intended to be a private class except for those who want to extend the SDK itself and add more
> functionalities.


| Param | Type | Description |
| --- | --- | --- |
| [definition] | <code>[definition](#Property..definition)</code> | Every constructor inherited from `Property` is required to call the super constructor function. This implies that construction parameters of every inherited member is propagated to be sent up to this point. |

<a name="Property+id"></a>

### property.id : <code>String</code>
The `id` of the property is a unique string that identifies this property and can be used to refer to
this property from relevant other places. It is a good practice to define the id or let the system
auto generate a UUID if one is not defined for properties that require an `id`.

**Kind**: instance property of <code>[Property](#Property)</code>  
**Note**: The property can also be present in the `postman_id` meta in case it is not specified in the
object. An auto-generated property is used wherever one is not specified  
<a name="Property+name"></a>

### property.name : <code>String</code>
A property can have a distinctive and human-readable name. This is to be used to display the name of the
property within Postman, Newman or other runtimes that consume collection. In certain cases, the absence
of name might cause the runtime to use the `id` as a fallback.

**Kind**: instance property of <code>[Property](#Property)</code>  
<a name="Property+disabled"></a>

### property.disabled : <code>Boolean</code>
This (optional) flag denotes whether this property is disabled or not. Usually, this is helpful when a
property is part of a [PropertyList](#PropertyList). For example, in a PropertyList of [Header](#Header)s, the ones
that are disabled can be filtered out and not processed.

**Kind**: instance property of <code>[Property](#Property)</code>  
**Optional**:   
<a name="PropertyBase+description"></a>

### property.description : <code>[Description](#Description)</code>
The `description` property holds the detailed documentation of any property. The description can be written
in plain text, html or markdown as mentioned in [format](#Description.format) enumeration. It is recommended
that this property be updated using the [describe](#describe) function.

**Kind**: instance property of <code>[Property](#Property)</code>  
**Overrides:** <code>[description](#PropertyBase+description)</code>  
**See**: Property#describe  
**Example** *(Accessing descriptions of all root items in a collection)*  
```js
var fs = require('fs'), // needed to read JSON file from disk
    Collection = require('postman-collection').Collection,
    myCollection;

// Load a collection to memory from a JSON file on disk (say, sample-collection.json)
myCollection = new Collection(JSON.stringify(fs.readFileSync('sample-collection.json').toString()));

// Log the description of all root items
myCollection.item.all().forEach(function (item) {
    console.log(item.name || 'Untitled Item');
    item.description && console.log(item.description.toString());
});
```
<a name="Property+describe"></a>

### property.describe(content, [type])
This function allows to describe the property for the purpose of detailed identification or documentation
generation. This function sets or updates the `description` child-property of this property.

**Kind**: instance method of <code>[Property](#Property)</code>  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| content | <code>String</code> |  | The content of the description can be provided here as a string. Note that it is expected that if the content is formatted in any other way than simple text, it should be specified in the subsequent `type` parameter. |
| [type] | <code>String</code> | <code>&quot;text/plain&quot;</code> | The type of the content can be one of the values mentioned in [format](#Description.format) enumeration - namely `text/plain`, `text/markdown` or `text/html`. |

**Example** *(Add a description to an instance of Collection)*  
```js
 var Collection = require('postman-collection').Collection,
    mycollection;

// create a blank collection
myCollection = new Collection();
myCollection.describe('Hey! This is a cool collection.');

console.log(myCollection.description.toString()); // read the description
```
<a name="PropertyBase+forEachParent"></a>

### property.forEachParent([options], iterator)
Invokes the given iterator for every parent in the parent chain of the given element.

**Kind**: instance method of <code>[Property](#Property)</code>  
**Todo**

- [ ] Cache the results


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [options] | <code>Object</code> &#124; <code>Boolean</code> | <code>{}</code> | A set of options for the parent chain traversal. |
| [options.withRoot] | <code>Boolean</code> | <code>false</code> | Set to true to include the collection object as well. |
| iterator | <code>function</code> |  | The function to call for every parent in the ancestry chain. |

<a name="PropertyBase+findInParents"></a>

### property.findInParents(property)
Tries to find the given property locally, and then proceeds to lookup in each parent,
going up the chain as necessary.

**Kind**: instance method of <code>[Property](#Property)</code>  

| Param | Type |
| --- | --- |
| property | <code>String</code> | 

<a name="PropertyBase+toJSON"></a>

### property.toJSON()
Returns the JSON representation of a property, which conforms to the way it is defined in a collection.
You can use this method to get the instantaneous representation of any property, including a [Collection](#Collection).

**Kind**: instance method of <code>[Property](#Property)</code>  
<a name="PropertyBase+meta"></a>

### property.meta() ⇒ <code>\*</code>
Returns the meta keys associated with the property

**Kind**: instance method of <code>[Property](#Property)</code>  
<a name="PropertyBase+parent"></a>

### property.parent() ⇒ <code>\*</code> &#124; <code>undefined</code>
Returns the parent of item

**Kind**: instance method of <code>[Property](#Property)</code>  
<a name="Property.replaceSubstitutions"></a>

### Property.replaceSubstitutions(str, variables) ⇒ <code>String</code>
This function accepts a string followed by a number of variable sources as arguments. One or more variable
sources can be provided and it will use the one that has the value in left-to-right order.

**Kind**: static method of <code>[Property](#Property)</code>  

| Param | Type |
| --- | --- |
| str | <code>String</code> | 
| variables | <code>[VariableList](#VariableList)</code> &#124; <code>Object</code> &#124; <code>Array.&lt;(VariableList\|Object)&gt;</code> | 

<a name="Property.replaceSubstitutionsIn"></a>

### Property.replaceSubstitutionsIn(obj, variables, [mutate]) ⇒ <code>Object</code>
This function accepts an object followed by a number of variable sources as arguments. One or more variable
sources can be provided and it will use the one that has the value in left-to-right order.

**Kind**: static method of <code>[Property](#Property)</code>  

| Param | Type | Default |
| --- | --- | --- |
| obj | <code>Object</code> |  | 
| variables | <code>Array.&lt;(VariableList\|Object)&gt;</code> |  | 
| [mutate] | <code>Boolean</code> | <code>false</code> | 

<a name="Property..definition"></a>

### Property~definition
**Kind**: inner typedef of <code>[Property](#Property)</code>  
**Properties**

| Name | Type |
| --- | --- |
| id | <code>String</code> | 
| name | <code>String</code> | 
| disabled | <code>Boolean</code> | 

<a name="ProxyConfigList"></a>

## ProxyConfigList ⇐ <code>[PropertyList](#PropertyList)</code>
**Kind**: global class  
**Extends:** <code>[PropertyList](#PropertyList)</code>  

* [ProxyConfigList](#ProxyConfigList) ⇐ <code>[PropertyList](#PropertyList)</code>
    * [new ProxyConfigList(populate)](#new_ProxyConfigList_new)
    * _instance_
        * [.resolve([url])](#ProxyConfigList+resolve) ⇒ <code>[definition](#ProxyConfig..definition)</code>
        * [.insert(item, [before])](#PropertyList+insert)
        * [.insertAfter(item, [after])](#PropertyList+insertAfter)
        * [.append(item)](#PropertyList+append)
        * [.prepend(item)](#PropertyList+prepend)
        * [.add(item)](#PropertyList+add)
        * [.remove(predicate, context)](#PropertyList+remove)
        * [.clear()](#PropertyList+clear)
        * [.populate(items)](#PropertyList+populate)
        * [.repopulate(items)](#PropertyList+repopulate)
        * [.all()](#PropertyList+all) ⇒ <code>Object</code>
        * [.one(id)](#PropertyList+one) ⇒ <code>PropertyList.Type</code>
        * [.get(key)](#PropertyList+get) ⇒ <code>PropertyList.Type</code>
        * [.each()](#PropertyList+each)
        * [.filter(rule)](#PropertyList+filter)
        * [.find(rule, [context])](#PropertyList+find) ⇒ <code>[Item](#Item)</code> &#124; <code>[ItemGroup](#ItemGroup)</code>
        * [.map(iterator, context)](#PropertyList+map)
        * [.count()](#PropertyList+count) ⇒ <code>Number</code>
        * [.idx(index)](#PropertyList+idx) ⇒ <code>PropertyList.Type</code>
        * [.indexOf(item)](#PropertyList+indexOf) ⇒ <code>Number</code>
        * [.has(item)](#PropertyList+has) ⇒ <code>Boolean</code>
        * [.eachParent(iterator, [context])](#PropertyList+eachParent)
        * [.toObject()](#PropertyList+toObject) ⇒ <code>Object</code>
        * [.toString()](#PropertyList+toString) ⇒ <code>String</code>
    * _static_
        * [.isProxyConfigList(obj)](#ProxyConfigList.isProxyConfigList) ⇒ <code>Boolean</code>

<a name="new_ProxyConfigList_new"></a>

### new ProxyConfigList(populate)

| Param | Type | Description |
| --- | --- | --- |
| populate | <code>Array</code> | The list of proxy objects |

**Example** *(Create a new ProxyConfigList)*  
```js
var ProxyConfigList = require('postman-collection').ProxyConfigList,
    myProxyConfig = new ProxyConfigList({}, [
             {match: 'https://example.com/*',server: 'https://proxy.com',tunnel: true},
             {match: 'https://example2.com/*',server: 'http://proxy2.com'},
         ]);
```
<a name="ProxyConfigList+resolve"></a>

### proxyConfigList.resolve([url]) ⇒ <code>[definition](#ProxyConfig..definition)</code>
Matches and gets the proxy config for the particular url

**Kind**: instance method of <code>[ProxyConfigList](#ProxyConfigList)</code>  
**Returns**: <code>[definition](#ProxyConfig..definition)</code> - The matched proxyConfig object  

| Param | Type | Description |
| --- | --- | --- |
| [url] | <code>String</code> | The url for which the proxy config needs to be fetched |

<a name="PropertyList+insert"></a>

### proxyConfigList.insert(item, [before])
Insert an element at the end of this list. When a reference member specified via second parameter is found, the
member is inserted at an index before the reference member.

**Kind**: instance method of <code>[ProxyConfigList](#ProxyConfigList)</code>  

| Param | Type |
| --- | --- |
| item | <code>PropertyList.Type</code> | 
| [before] | <code>PropertyList.Type</code> &#124; <code>String</code> | 

<a name="PropertyList+insertAfter"></a>

### proxyConfigList.insertAfter(item, [after])
Insert an element at the end of this list. When a reference member specified via second parameter is found, the
member is inserted at an index after the reference member.

**Kind**: instance method of <code>[ProxyConfigList](#ProxyConfigList)</code>  

| Param | Type |
| --- | --- |
| item | <code>PropertyList.Type</code> | 
| [after] | <code>PropertyList.Type</code> &#124; <code>String</code> | 

<a name="PropertyList+append"></a>

### proxyConfigList.append(item)
Adds or moves an item to the end of this list

**Kind**: instance method of <code>[ProxyConfigList](#ProxyConfigList)</code>  

| Param | Type |
| --- | --- |
| item | <code>PropertyList.Type</code> | 

<a name="PropertyList+prepend"></a>

### proxyConfigList.prepend(item)
Adds or moves an item to the beginning of this list

**Kind**: instance method of <code>[ProxyConfigList](#ProxyConfigList)</code>  

| Param | Type |
| --- | --- |
| item | <code>PropertyList.Type</code> | 

<a name="PropertyList+add"></a>

### proxyConfigList.add(item)
Add an item or item definition to this list

**Kind**: instance method of <code>[ProxyConfigList](#ProxyConfigList)</code>  
**Todo**

- [ ] - remove item from original parent if already it has a parent
- validate that the original parent's constructor matches this parent's constructor


| Param | Type |
| --- | --- |
| item | <code>Object</code> &#124; <code>PropertyList.Type</code> | 

<a name="PropertyList+remove"></a>

### proxyConfigList.remove(predicate, context)
Removes all elements from the PropertyList for which the predicate returns truthy.

**Kind**: instance method of <code>[ProxyConfigList](#ProxyConfigList)</code>  

| Param | Type | Description |
| --- | --- | --- |
| predicate | <code>function</code> &#124; <code>String</code> &#124; <code>Type</code> |  |
| context | <code>Object</code> | Optional context to bind the predicate to. |

<a name="PropertyList+clear"></a>

### proxyConfigList.clear()
Removes all items in the list

**Kind**: instance method of <code>[ProxyConfigList](#ProxyConfigList)</code>  
<a name="PropertyList+populate"></a>

### proxyConfigList.populate(items)
Load one or more items

**Kind**: instance method of <code>[ProxyConfigList](#ProxyConfigList)</code>  

| Param | Type |
| --- | --- |
| items | <code>Object</code> &#124; <code>Array</code> | 

<a name="PropertyList+repopulate"></a>