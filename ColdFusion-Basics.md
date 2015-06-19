Setting a variable in CFML
<pre>&lt;cfset var1 = "hello world" &gt;
</pre>
Setting a variable in CFscript
<pre>&lt;cfscript&gt;
 var1 = "hello world";
&lt;/cfscript&gt;
</pre>
Cfdump (dump the cgi scope)
<pre>&lt;cfdump var = "example"&gt;
</pre>
CF Datatypes: CF is a typeless environment. This means datatypes are determined at runtime.
 
The Four Main Data Types: lists, arrays, structures and queries

CF Array
<pre>&lt;
&lt;!--- Make an array ---&gt; 
<cfset MyNewArray = ArrayNew(1)&gt;  
<!--- set some elements ---&gt;  
<cfset MyNewArray[1] = "element one"&gt;  
<cfset MyNewArray[2] = "element two"&gt; 
<cfset MyNewArray[3] = "element three"&gt;  
&gt;</pre>
control structures (ifs and loops)