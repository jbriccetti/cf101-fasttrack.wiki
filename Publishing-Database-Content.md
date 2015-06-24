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
  Select FirstName, LastName, Age, Email
  From Artists
&lt;/cfquery&gt;

&lt;cfdump var="#qryArtists#"/&gt;
</pre>

Displaying a Queried Database
<pre>
&lt;cfoutput query="qryArtists" startrow="1" maxrows="5"&gt;
  #Age#: #LastName#, #FirstName#
&lt;/cfoutput&gt;
</pre>

cfqueryparam

Verifies the data type of a query parameter and, for DBMSs that support bind variables, enables ColdFusion to use bind variables in the SQL statement. Bind variable usage enhances performance when executing a cfquery statement multiple times.

This tag is nested within a cfquery tag, embedded in a query SQL statement. If you specify optional parameters, this tag performs data validation.

Adobe recommends that you use the cfqueryparam tag within every cfquery tag, to help secure your databases from unauthorized users.
<pre>
&lt;cfquery  
    name="query name" 
    datasource="data source name" 
    ...other attributes... &gt;
    SQL STATEMENT column_name = 
    &lt;cfqueryparam value="parameter value" 
        cfsqltype="parameter type" 
        list="yes|no" 
        maxlength="maximum parameter length" 
        null="yes|no" 
        scale="number of decimal places" 
        separator="separator character"&gt; 
&lt;/cfquery&gt;
</pre>

cfparam

Tests for the existence of a parameter (that is, a variable), validates its data, and, if a default value is not assigned, optionally provides one.

<pre>
&lt;cfparam  
    name = "parameter name" 
    default = "value" 
    max = "value" 
    min = "value" 
    pattern = "regular expression" 
    type = "data_type"&gt;
</pre>