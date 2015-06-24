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

Creating a Results Page
<pre>
&lt;html&gt;
&lt;head&gt; 
    &lt;title&gt;Search Results&lt;/title&gt; 
&lt;/head&gt;
&lt;body&gt;
&lt;cfsearch  
    name = "codecoll_results" 
    collection = "CodeColl" 
    criteria = "#Form.criteria#" 
    contextPassages = "1" 
    contextBytes = "300" 
    maxrows = "100"&gt; 
 
&lt;h2&gt;Search Results&lt;/h2&gt;
&lt;cfoutput&gt;
Your search returned #codecoll_results.RecordCount# file(s). 
&lt;/cfoutput&gt; 
 
&lt;cfoutput query="codecoll_results"&gt; 
    &lt;p&gt;
    File: &lt;a href="#URL#"&gt;#Key#&lt;/a&gt;&lt;br&gt; 
    Document Title (if any): #Title#&lt;br&gt; 
    Score: #Score#&lt;br&gt; 
    Summary: #Summary#&lt;br&gt; 
    Highlighted Summary: #context#&lt;/p&gt;
&lt;/cfoutput&gt; 
&lt;/body&gt; 
&lt;/html&gt;
</pre>