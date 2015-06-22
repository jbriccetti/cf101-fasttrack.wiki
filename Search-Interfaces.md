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