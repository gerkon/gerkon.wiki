## Routing
Route is a rule pointing which controllers must process this request.

### Adding a route
**app.route([requestMethods], routingRule, controllers)**

Method adds a routing rule.

Args:
 * **requestMethod** {string|Array} Optional. Valid HTTP request method or an array of request methods. Default: all available request methods.
```js
app.route('get', ...
app.route('post', ...
app.route(['get', 'post'], ...
app.route(['get', 'post', 'put', 'head', 'patch', 'delete', 'option'], ...
```
 * **routingRule** {string|RegExp} Required. String rule or a regular expression describing which urls should be affected by this rule.
```js
app.route('/myroute', ...
app.route('/myroute/<pageId>{/download}', ...
app.route(/^user\/\d{4}\/?$/, ...
```
 * **controllers** {function|Array} Required. Controller function or an array of functions which will be process request.
```js
app.route('/', (req, res) => {});
app.route('/', [
    (req, res) => { console.log('controller1'); },
    (req, res) => { console.log('controller2'); }
]);
```
More details about controllers.
### Special characters
| Special character | Example          | Match     | Not match | Meaning            |
|:-----------------:|:-----------------|:----------|:----------|:-------------------|
|``*``              |``/foo/*``        |``/foo/``, ``/foo/bar``, ``/foo/bar/bar2``, etc|``/foobar``, ``/foo``, etc| Any string.|
|``{}``             |``/foo{/bar}``    |``/foo``, ``/foo/bar``|``/foo/bar/bar2``, ``/foo/bar/``, etc| Optional part of url. |
|``<>``             |``/user/<userId>``|``/user/345``, ``/user/frux``, etc|``/user/``, ``/user/frux/profile``, etc| Named URL params. Data provided in url may be accessed by **``req.params``** object (e.g. ``req.params.userId``).|