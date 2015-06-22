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
<pre>
&lt;html&gt; 
&lt;head&gt;
&lt;title&gt;Update Form&lt;/title&gt; 
&lt;/head&gt; 
 &lt;body&gt; 
&lt;cfquery name="GetRecordtoUpdate" datasource="cfdocexamples"&gt; 
    SELECT * FROM Employee 
    WHERE Emp_ID = #URL.Emp_ID# 
&lt;/cfquery&gt;
 
 
&lt;cfoutput query="GetRecordtoUpdate"&gt; 
&lt;table&gt; 
&lt;form action="update_action.cfm" method="Post"&gt; 
    &lt;input type="Hidden" name="Emp_ID" value="#Emp_ID#"&gt;&lt;br&gt;
&lt;tr&gt;
    &lt;td&gt;First Name:&lt;/td&gt; 
    &lt;td&gt;&lt;input type="text" name="FirstName" value="#FirstName#"&gt;&lt;/td&gt; 
&lt;/tr&gt; 
&lt;tr&gt; 
    &lt;td&gt;Last Name:&lt;/td&gt; 
    &lt;td&gt;&lt;input type="text" name="LastName" value="#LastName#"&gt;&lt;/td&gt; 
&lt;/tr&gt; 
&lt;tr&gt; 
    &lt;td&gt;Department Number:&lt;/td&gt; 
    &lt;td&gt;&lt;input type="text" name="Dept_ID" value="#Dept_ID#"&gt;&lt;/td&gt; 
&lt;/tr&gt; 
&lt;tr&gt; 
    &lt;td&gt;Start Date:&lt;/td&gt; 
    &lt;td&gt;&lt;input type="text" name="StartDate" value="#StartDate#"&gt;&lt;/td&gt; 
&lt;/tr&gt; 
&lt;tr&gt; 
    &lt;td&gt;Salary:&lt;/td&gt; 
    &lt;td&gt;&lt;input type="text" name="Salary" value="#Salary#"&gt;&lt;/td&gt; 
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
