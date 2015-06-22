Inserting Data 
<pre>
&lt;cfquery name="qryArtists" datasource="cfartgallery"&gt;
Insert Into Artists
(
    artistid
  , price
  , title
)
Values
(
    &lt;cfqueryparam cfsqltype="cf_sql_integer" value="#form.artistid#"/&gt;
  , &lt;cfqueryparam cfsqltype="cf_sql_integer" value="#form.price#"/&gt;
  , &lt;cfqueryparam cfsqltype="cf_sql_varchar" value="#form.title#"/&gt;
)
&lt;/cfquery&gt;
</pre>