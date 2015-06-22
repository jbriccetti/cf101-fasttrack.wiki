Querying a Database Table
<pre>
&lt;cfquery  
    name="query name" 
    blockFactor="block size" 
    cachedAfter="date"  
    cachedWithin="timespan" 
    dataSource="data source name" 
    dbtype="query" 
    debug="yes|no"
    maxRows="number" 
    ormOptions="#orm options structure#"
    username="user name"
    password="password" 
    result="result name" 
    timeout="seconds"&gt;
    ... sql statement ...
&lt;/cfquery&gt;
</pre>
