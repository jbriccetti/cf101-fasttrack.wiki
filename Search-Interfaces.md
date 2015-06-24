Creating a search form
<pre>
&lt;html&gt;
&lt;head&gt;
&lt;meta charset="UTF-8"&gt;
&lt;title>Search Page&lt;/title&gt;
&lt;/head&gt;

&lt;body&gt;
&lt;div class="container"&gt;
	&lt;form method="post" action="search-results.cfm"&gt;
      &lt;div class="form-group"&gt;
        &lt;label for="exampleInputEmail1"&gt;Last Name&lt;/label&gt;
        &lt;input name="last_name" type="text" class="form-control" id="exampleInputEmail1"&gt;
      &lt;/div&gt;
      &lt;div class="form-group"&gt;
        &lt;label for="exampleInputPassword1"&gt;First Name&lt;/label&gt;
        &lt;input name="first_name" type="text" class="form-control" id="exampleInputPassword1"&gt;
      &lt;/div&gt;
      &lt;button type="submit" class="btn btn-default"&gt;Submit&lt;/button&gt;
    &lt;/form&gt;
&lt;/div&gt;
&lt;/body&gt;
&lt;/html&gt;
</pre>

Creating A Results Page
<pre>
&lt;!--- validate parameters ---&gt;
&lt;cfparam name="form.first_name" default="" /&gt;
&lt;cfparam name="form.last_name" default="" /&gt;


&lt;!--- query the database using passed search engine ---&gt;
&lt;cfquery name="q" datasource="#dsn#" result="info"&gt;
  SELECT *  
  FROM employees 
  &lt;!--- add where clause based on passed params ---&gt;
  WHERE first_name LIKE '#form.first_name#%'
  AND last_name LIKE '#form.last_name#%'
&lt;/cfquery&gt;

&lt;!doctype html&gt;
&lt;html&gt;
&lt;head&gt;
&lt;meta charset="UTF-8"&gt;
&lt;title&gt;Search Results&lt;/title&gt;
&lt;/head&gt;

&lt;body&gt;
&lt;div class="container"&gt;
&lt;cfdump var="#form#"/&gt;
&lt;ol class="list-group"&gt;
	&lt;cfoutput query="q" maxrows="100"&gt;
            &lt;li class="list-group-item"&gt;&lt;a href="details.cfm?emp_no=#q.emp_no#"&gt;#last_name#, #first_name#&lt;/a&gt;&lt;/li&gt;
    &lt;/cfoutput&gt;
&lt;/ol&gt;
&lt;/div&gt;
&lt;/body&gt;
&lt;/html&gt;
</pre