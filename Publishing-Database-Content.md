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

Dumping A Database
<pre>
&lt;cfquery name="qryArtists" datasource="cfartgallery"&gt;
  Select FirstName, LastName, Department, Email
  From Artists
&lt;/cfquery&gt;

&lt;cfdump var="#qryArtists#"/&gt;
</pre>

Displaying a Queried Database
<pre>
&lt;cfoutput
    query="query name" 
    group="query column" 
    groupCaseSensitive="yes|no" 
    maxRows="maximum rows to display" 
    startRow="start row"&gt;
&lt;/cfoutput&gt;
&lt;/cfoutput>

&lt;cfloop  
    query="query name" 
    startRow="row number" 
    endRow="row number"&gt;
&lt;/cfoutput&gt;
&lt;/cfloop&gt;

&lt;cfoutput query="qryArtists" startrow="1" maxrows="5"&gt;
  #Age#: #LastName#, #FirstName#
&lt;/cfoutput&gt;
</pre>