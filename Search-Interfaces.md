Creating a search form
<pre>
&lt;html&gt;
&lt;head&gt; 
    &lt;title&gt;Searching a collection&lt;/title&gt; 
&lt;/head&gt; 
&lt;body&gt; 
&lt;h2&gt;Searching a collection&lt;/h2&gt; 
 
&lt;form method="post" action="example_search_action.cfm"&gt; 
    &lt;p&gt;&lt;input type="text" name="criteria" size="50" maxLength="50"&gt; &lt;/p&gt;
    &lt;input type="submit" value="Search"&gt;  
&lt;/form&gt;
&lt;/body&gt;
&lt;/html&gt;
</pre>

Creating a Results Page
<html> 
<head> 
    <title>Search Results</title> 
</head> 
<body> 
<cfsearch  
    name = "codecoll_results" 
    collection = "CodeColl" 
    criteria = "#Form.criteria#" 
    contextPassages = "1" 
    contextBytes = "300" 
    maxrows = "100"> 
 
<h2>Search Results</h2> 
<cfoutput> 
Your search returned #codecoll_results.RecordCount# file(s). 
</cfoutput> 
 
<cfoutput query="codecoll_results"> 
    <p> 
    File: <a href="#URL#">#Key#</a><br> 
    Document Title (if any): #Title#<br> 
    Score: #Score#<br> 
    Summary: #Summary#<br> 
    Highlighted Summary: #context#</p> 
</cfoutput> 
</body> 
</html>