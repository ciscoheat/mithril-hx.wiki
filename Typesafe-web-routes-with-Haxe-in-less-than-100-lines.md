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

_To be continued_
