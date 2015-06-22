Creating a search form
<pre>
&lt;html&gt;
&lt;head&gt; 
    &lt;title&gt;Searching a collection&lt;/title&gt; 
&lt;/head&gt; 
&lt;body&gt; 
&lt;h2&gt;Searching a collection&lt;/h2&gt; 
 
&lt;form method="post" action="collection_search_action.cfm"&gt; 
    &lt;p>Enter search term(s) in the box below. You can use AND, OR, NOT, and 
    parentheses. Surround an exact phrase with quotation marks.&lt;/p&gt; 
    &lt;p&gt;&lt;input type="text" name="criteria" size="50" maxLength="50"&gt; 
    &lt;/p&gt;
    &lt;input type="submit" value="Search"&gt;  
&lt;/form&gt;
&lt;/body&gt;
&lt;/html&gt;
</pre>