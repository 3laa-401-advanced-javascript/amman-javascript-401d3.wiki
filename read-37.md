# Redux - Combined Reducers
Combine reducers take a hash of reducers and returns a reducer The resulting reducer represents an object of the same shape as the hash.

the combineReducers helper function turns an object whose values are different reducing functions into a single reducing function you can pass to create store.

The resulting reducer calls every child reducer, and gathers their results into a single state object and  The state produced by combineReducers() namespaces the states of each reducer under their keys as passed to combineReducers()

### Arguments
reducers: An object whose values correspond to different reducing functions that need to be combined into one See the notes below for some rules every passed reducer must follow.

