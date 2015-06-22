ColdFusion applications do not really exist. At least not in the way you might think of a traditional desktop application that has a running process. ColdFusion applications do not have a constant process. Instead, they have memory scopes. Each application has its own name which ties it to a chunk of memory somewhere. Every time you define an application through the Application.cfc (or CFApplication), what you are really doing it associating the current page request to the chunk of memory that is associated with that application name.

When you start to look at ColdFusion applications this way, it becomes a little more clear why you cannot explicitly kill an application or a session; there simply is nothing to kill. An application doesn't run unless you have a running page that requests to be associated with it.

Application.cfc runs only for network requests. In order for an Application.cfc to fire there must have been a network request to a resource.

Variables inside the Application.cfc are globally accessible. This makes it a great place to assign variables which will be used in numerous section of your code.  

It should also be noted that if an Application.cfc does not exist in the current directory, it will look one folder up for one. This process will repeat until an Application.cfc is found. 