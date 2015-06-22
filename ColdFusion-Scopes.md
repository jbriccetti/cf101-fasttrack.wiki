ColdFusion variables come in many different types. Firstly, all variables belong to a scope. There are many different scopes and each variable created in your application belongs to one of these scopes. Secondly, all variables can be either local or global. Thirdly, all variables are either persistent or non-persistent.

A variable's scope is determined by its origin. The scope determines a number of properties about the variable, such as its life span, timeout, and storage location, and therefore, how it can be used.

| Scope         | Created By    |Visibility |
| ------------- |:-------------:| -----:|
|Variable| cfset | only during the execution of the template.|
|URL| query string or HTTP GET| available for the current request. |
|Form | from a form (HTTP POST)|available for the current request.|