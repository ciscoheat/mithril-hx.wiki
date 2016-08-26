[Haxe](https://haxe.org) can provide a nice extra level of security with macros, enabling compile-time checking of code with practically no extra work.

Take web routes for example. Usually defined as strings, and a bit hard to keep track of in larger projects:

```
/customers
/customer/:id
/customer/:id/orders
/posts
/post/:date/:sort?
...etc
```

They are defined on the server, and called upon in the client through ajax requests, redirects or normal link clicks. A mistype or forgetting about a change can bring the system down, and having unit tests for every route combination is, as we know, [wasteful](http://rbcs-us.com/documents/Why-Most-Unit-Testing-is-Waste.pdf).

Haxe and macros to the rescue! A route is quite simple in essence. A slash-segmented string with constant values and parameters, some optional. As an array, it may be expressed as:

```haxe
['customer', ':id', 'orders']
```

Now if we call a route in a similar way...

```haxe
['customer', customer.id, 'orders']
```

...we could use this to verify at compile-time that the call and the defined routes actually matches!

## Defining the routes

We'd still like to keep the string route format, to keep the programmers happy. Fortunately with macros, we can parse the string and split it, building up a list for each defined route. Let's start a class for that:

```haxe
#if macro
import haxe.macro.Context;
import haxe.macro.Expr;

using StringTools;
using Lambda;

private typedef RouteList = Array<Array<String>>;
#end

class Routes
{
	#if macro
	static var definedRoutes(default, null) : RouteList;
	#end

	macro public static function defineRoute(route : String) : Expr {
		var array = route.split('/');
		if (array[0].length == 0) array.shift(); // Removing initial slash

		function mapRoute(a : Array<String>) {
			definedRoutes.push(a.map(function(s) return s.startsWith(':') ? '' : s));
		}

		mapRoute(array);
		
		while (array.length > 0 && array[array.length - 1].endsWith('?')) {
			array.pop();
			mapRoute(array);
		}
		
		return macro $v{route};
	}	
}
```

This method transforms a route string to an array of segments. Constants are stored as-is, but parameters (segments starting with a colon) cannot be checked since they can contain any value, so they are left blank to signify "any value". Finally optional segments are included by shortening the route list for each optional parameter, and the string is just passed through to the compiler with `return macro $v{route}`.

The routes are stored in a macro-only, static `RouteList` var. This is what we will compare the called routes against when compilation is finished. 

This can now be used, for example if you're making an app with Node/Express, to define routes with a very small modification:

```haxe
import Routes.defineRoute as route;

app.get(route('/customer/:id'), function(req, res) {
	// Serve customer data
});

app.get(route('/customer/:id/orders'), function(req, res) {
	// Serve customer orders
});
```

The macro will simply parse the route, add it to the list for checking later, and return the string with no modifications.

Now when we can define routes, let's create a method for calling them. The input is slightly more complicated here however. There will be parameters sent at runtime, so we cannot use strings anymore. This is because a http request in the client could look like this:

```haxe
var result = haxe.Http.requestUrl("/customer/" + customer.id);
```

But that would be sent to the macro as an `EBinop` expression, which can be a bit complicated to handle. So to keep things simple, passing an array instead is much better. Then we can actually make use of the [Rest argument](https://haxe.org/manual/macro-rest-argument.html) macro feature, so we can build the route as a function with any number of arguments.

Lets also use the excellent warning/error feature, so the compiler will alert us on a problem at the correct place in the code. So we want a (code) `Position` mapped to a route, which is an `Array<String>`.

Haxe has some problems with `Position` used in a `Map`, so it needs to be transformed using `Context.getPosInfos` first. Now let's write some code, finally!

```haxe
private typedef RouteCalls = Map<{min: Int, max: Int, file: String}, Array<String>>;

class Routes
{
	// ...continued

	#if macro
	static var calledRoutes(default, null) : RouteCalls;
	#end

	macro public static function callRoute(values : Array<Expr>) : Expr {
		var route = values.map(function(e) return switch(e.expr) {
			case EConst(CString(s)): s;
			case _: '';
		});
		if (route[0].length == 0) route.shift(); // Removing initial slash
		
		calledRoutes.set(Context.getPosInfos(Context.currentPos()), route);
		
		return macro '/' + $a{values}.join('/');
	}
}
```

It's similar to the `defineRoute` method, and in the end it will transform the array back to a string. This also provides some additional type-safety, since the compiler only allows `Array<String>` as input to this method.

Now the client http request will be written as:

```haxe
import Routes.callRoute as callRoute;

var result = haxe.Http.requestUrl(callRoute("customer", customer.id));
```

