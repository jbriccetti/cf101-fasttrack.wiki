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

Updating Data

The following are the key differences between an update form and an insert form:

An update form contains a reference to the primary key of the record that is being updated.
A primary key is a fields in a database table that uniquely identifies each record. For example, in a table of artists names and addresses, only the Art_ID is unique to each record.
An update form is populated with existing record data.
The easiest way to designate the primary key in an update form is to include a hidden input field with the value of the primary key for the record you want to update. The hidden field indicates to ColdFusion which record to update.

<pre>
&lt;html&gt; 
&lt;head&gt;
&lt;title&gt;Update Form&lt;/title&gt; 
&lt;/head&gt; 
 &lt;body&gt; 
&lt;cfquery name="GetRecordtoUpdate" datasource="cfartgallery"&gt; 
    SELECT * FROM Artists 
    WHERE Art_ID = #URL.Art_ID# 
&lt;/cfquery&gt;
 
 
&lt;cfoutput query="GetRecordtoUpdate"&gt; 
&lt;table&gt; 
&lt;form action="update_action.cfm" method="Post"&gt; 
    &lt;input type="Hidden" name="Art_ID" value="#Art_ID#"&gt;&lt;br&gt;
&lt;tr&gt;
    &lt;td&gt;First Name:&lt;/td&gt; 
    &lt;td&gt;&lt;input type="text" name="FirstName" value="#FirstName#"&gt;&lt;/td&gt; 
&lt;/tr&gt; 
&lt;tr&gt; 
    &lt;td&gt;Last Name:&lt;/td&gt; 
    &lt;td&gt;&lt;input type="text" name="LastName" value="#LastName#"&gt;&lt;/td&gt; 
&lt;/tr&gt;  
&lt;tr&gt; 
    &lt;td>Contractor:&lt;/td&gt; 
    &lt;td&gt;&lt;cfif #Contract# IS "Yes"> 
        &lt;input type="checkbox" name="Contract" checked&gt;Yes 
    &lt;cfelse&gt; 
        &lt;input type="checkbox" name="Contract"&gt;Yes 
    &lt;/cfif&gt;&lt;/td&gt;
&lt;/tr&gt; 
&lt;tr&gt; 
    &lt;td&gt;&nbsp;&lt;/td&gt; 
    &lt;td&gt;&lt;input type="Submit" value="Update Information"&gt;&lt;/td&gt; 
&lt;/tr&gt; 
&lt;/form&gt; 
&lt;/table&gt; 
&lt;/cfoutput&gt; 
 
&lt;/body&gt; 
&lt;/html&gt;
</pre>

Deleting Data
<pre>
&lt;cfquery datasource="cfartgallery"
Delete From App.art
 Where artistid = &lt;cfqueryparam cfsqltype="cf_sql_integer" value="#url.artistsid#"/&gt;
&lt;/cfquery&gt;
</pre>
