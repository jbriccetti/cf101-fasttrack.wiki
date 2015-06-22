ColdFusion variables come in many different types. Firstly, all variables belong to a scope. There are many different scopes and each variable created in your application belongs to one of these scopes. Secondly, all variables can be either local or global. Thirdly, all variables are either persistent or non-persistent.

A variable's scope is determined by its origin. The scope determines a number of properties about the variable, such as its life span, timeout, and storage location, and therefore, how it can be used.

| Scope         | Created By    |Visibility |
| ------------- |:-------------:| -----:|
|Variable| Using cfset (default) | Only during the execution of the template.|
|URL| Query string or HTTP GET| Available for the current request. |
|Form | From a form (HTTP POST)|Available for the current request.|
|CGI |Variables sent from the browser |Available for the current request|
|Server|Variables that are associated with the current ColdFusion server|Persists across requests, and is available until the server shuts down.|
|Application|Shared amongst all connected clients for the current named application|Terminate on server shutdown|
|Session|Session variables to store a single visitor's data across requests|Only available to the current session or until server or application termination|
|Request|Data that must be available for the duration of one HTTP request|Available during the current request|
|Arguments|Variables passed in a call to a user-defined function or ColdFusion component method|Available during the current execution of a function|
|Attributes|Variables passed in as attributes to a ColdFusion custom tag|Available to custom tags|
|Local (function)|using the var keyword|Exist only while a function executes|