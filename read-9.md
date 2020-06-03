#  API Server

### router.param
Adds callback triggers to route parameters and its a part of the URL that will change based on the object we want to display
>the route. params take a name and a callback.

 there are 4 types of router. param 
1. req, the request object.
1. res, the response object.
1. next, indicating the next middleware function.
1. The value of the name parameter.
1. The name of the parameter.

# mongoose middleware
Middleware (also called pre and post hooks) are functions which are passed control during execution of asynchronous  functions also  inject logic at various points in the lifecycle of a data record


for example:
`schema.pre('find',function())`

`schema.pre('findOne',function())`



there are 4 types of mongoose middleware

1. document middleware

1. model middleware

1.aggregate middleware

1.query middleware

also there are types of mongoose middleware using this keyword

1.count

1.delete any

1.delete one

1.find

1.findOne

1.findOneAndDelete

1.findOneAndRemove

1.findOneAndUpdate

1.remove

1.update

1.updateOne

1.update any