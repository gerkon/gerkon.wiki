[Adding a route](#adding-a-route)
####Route rules

[Basic routes](#basic-routes)

[Routes with optional parts](#routes-with-optional-parts)

[Routes with parameters](#routes-with-parameters)

[Routes with asterisks](#routes-with-asterisk)

[Request method restriction](#request-method-restriction)

##Adding a route

Route can be added by using the `.route` method.

####Gerkon.route([methods], rule, controller)

**methods** _{string|Array}_ Method or an array of methods allowed by this route.

**rule** _{string}_ Routing rule. Required.

**controller** _{function|Array}_ Route controller or array of controllers. Required. If array provided controllers will be executed by the order.

##Basic routes

Basic rule is just a regular string containing exact url.

```js
Gerkon.route('/basic', function(req, res){
    res.send('Basic page');
})
```

The rule above matches only on `/basic`.

##Routes with optional parts

You can make a part of url optional by wrapping it in curly braces {}.

```js
Gerkon.route('/required-part{/optional-part}', function(req, res){
    res.send('Optional part page');
})
```

The rule above matches on `/required-part` and `/required-part/optional-part`.

##Routes with parameters

You can parse params from url and use it in your controller.

```js
Gerkon.route('/user/<userId>', function(req, res){
    res.send('Users id is ' + req.params.userId);
})
```

The rule above matches to /user/65, /user/Miky89 etc. Also you get parameter userId in your controller.

##Routes with asterisk

You can use asterisk symbol (*) as "any characters".

```js
Gerkon.route('/foo*', function(req, res){
    res.send('Url of this page starts from /foo');
})
```

The rule above matches to any url starts from /foo (/foo, /foobar, /foo/bar, /foo/ etc).

##Request method restriction

You can restrict route by request method or a list of methods this route will handle. If you don't specify method route will handle requests of any method.

```js
Gerkon.route('get', '/get-only-page', function(req, res){
    res.send('This page accessible only by get method');
})
```

The rule above matches to GET request to the page /get-only-page.

Also you can specify multiple methods as an array.

```js
Gerkon.route(['get', 'post'], '/get-and-post-page', function(req, res){
    res.send('This page accessible by GET and POST methods');
})
```

This route will handle requests by GET and POST method. But it won't handle PUT, DELETE or HEAD method requests.

Also Gerkon has **.get(rule, controller)** and **.post(rule, controller)** shorthands to add route with specified request method.