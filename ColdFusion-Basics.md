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

Commenting In Cold Fusion
<pre>&lt;!--- Comments look like this ---&gt;</pre>

CF Datatypes: CF is a typeless environment. This means datatypes are determined at runtime.
 
The Four Main Data Types: lists, arrays, structures and queries

CF Lists
<pre>
&lt;!--- Make a List ---&gt; 
&lt;cfset coldfusion_list = "Joe,Bob,Henry"&gt;

&lt;!--- Output List in Loop ---&gt; 
&lt;cfloop list="#coldfusion_list#" index="i"&gt;
   &lt;cfoutput&gt; #i# &lt;br /&gt;&lt;/cfoutput&gt;
&lt;/cfloop>
</pre>

CF Array
<pre>
&lt;!--- Make an array ---&gt; 

&lt;cfset MyNewArray = ArrayNew(1)&gt;  
&lt;!--- set some elements ---&gt;  
&lt;cfset MyNewArray[1] = "element one"&gt;  
&lt;cfset MyNewArray[2] = "element two"&gt; 
&lt;cfset MyNewArray[3] = "element three"&gt;  

&lt;!--- output array ---&gt;  
&lt;cfoutput&gt;
&lt;p&gt;Contents: #ArrayToList(MyNewArray)#&lt;/p&gt; 
&lt;/cfoutput&gt;
</pre>

Structures
<pre>
&lt;cfscript&gt;
&lt;!--- Create a Structure ---&gt;
    structObj = structNew();
&lt;!--- Insert new Name/Value to Structure ---&gt;
    structObj.foo = "bar";
    structObj['nom'] = "blah blah blah";
    structInsert(structObj, "uuid", "abc123");
&lt;/cfscript&gt;
</pre>

Queries
<pre>
&lt;!--- make a query on the datasource ---&gt;
&lt;cfquery name="qdetails" datasource="cfartgallery"&gt;
SELECT *
FROM art
&lt;/cfquery&gt;

&lt;!--- dump query to display ---&gt;
&lt;cfdump var="#qdetails#" /&gt;
</pre>

Operation Values

|  Syntax     | Operation   |
| ------------- |:-------------:|
|eq | equals|  
|deq | does not equal |  
|lt | less than  |
|lte | less than or equal to | 
|gt | greater than  |
|gte | greater than or equal to|

If Loop
<pre>
&lt;cfset band = "Pearl Jam"&gt;	
&lt;cfif band eq "Pearl Jam"&gt;
 		 Rock On Dude
&lt;/cfif&gt;
</pre>

Else Statement 
<pre>
&lt;cfset band = "Nickelback"&gt;	
&lt;cfif band eq "Pearl Jam"&gt;
 		 Rock On Dude
         &lt;cfelse&gt;
  	    Go Listen To Pearl Jam Instead. Nickelback is awful.
&lt;/cfif&gt;
</pre>

Index Loop

An index loop is a loop that continues for a specified number of times.
<pre>
&lt;cfloop from="1" to="5" index="i"&gt;
  		&lt;cfoutput&gt;[#i#]&lt;/cfoutput&gt;
&lt;/cfloop&gt;
</pre>

Conditional Loop

A conditional loop is a loop that executes while a condition is true.You use the condition attribute to specify the condition to use.
<pre>
&lt;cfset myVar=false/&gt;

&lt;cfloop condition="myVar eq false"&gt;
  &lt;cfoutput>
    myVar = &lt;b>#myVar#&lt;/b>  (still in loop)&lt;br /&gt;
  &lt;/cfoutput&gt;
  &lt;cfif RandRange(1,10) eq 10&gt;
    &lt;cfset myVar="true"&gt;
  &lt;/cfif&gt;
&lt;/cfloop&gt;

&lt;cfoutput&gt;
  myVar = &lt;b&gt;#myVar#&lt;/b&gt; (loop has finished)
&lt;/cfoutput&gt;
</pre>