# Express Routing & Connected API

Routing refers to how an application’s endpoints (URIs) respond to client requests for example you use
1-app.get() to handle get requests
2-app.post() to handle post requests
3-app.all() to handle all HTTP methods
4- app.use() to specify middleware as the callback function

# Route paths
Route paths define the endpoints at which requests can be made also Route paths can be strings, string patterns, or regular expressions.

# Route handlers
is a callback function that executes when a matching request type is found on the relevant route

#express.Router
Express router is a class which helps us to create router handler also it's like a mini express application
but provides us with the routing APIs like use, get, param