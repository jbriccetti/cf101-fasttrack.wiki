CFC is in its most basic form, is a collection of functions and properties stored in a file. In a wide perspective, CFCs represent an attempt to bring ColdFusion closer to an Object Oriented Programming (OOP) language. ColdFusion is in no way an OOP language, but thanks in part to CFCs, it does boast some of the attributes that make OOP languages so popular. For instance, ColdFusion gives developers the ability to extend a piece of code to include items from another piece of code; it also gives us the ability to transplant and reuse code across a variety of systems and applications.

CFCs are not your normal function inclusion pages. When you create a CFC, you gain access to many more features than you would if you created an include page that contained a bunch of functions. What exactly are these features and benefits?

**Security:** You have the ability restrict access to your CFCs, and the methods within them, based on user roles and settings in your CF setup.

**Extensibility:** CFCs can be expanded upon and they can share methods with other CFCs, much like Java and PHP classes. CFCs can also be called externally using the SOAP protocol or URL calls, which allows you to make them available to other programmers and other languages.

**Reusability:** If you code your CFC properly and are mindful of the implications of extensibility, your CFC can be shared and moved from server to server and script to script.

**Local Reusability:** Once a CFC method is invoked on a page, it's typically reusable throughout that page. There are some exceptions to this rule of thumb, but the potential for code reuse means you don't have to call the function multiple times on the same page.

**Documentation:** CFCs can generate their very own documentation using the hint attributes in the cfcomponent and cffunction tags.


Example CFC
<pre>
&lt;cfcomponent displayname="Artists"&gt;

  &lt;cffunction name="getArtists" returntype="query" output="no"&gt;
  
    &lt;cfargument name="art_id" type="numeric" required="yes"/&gt;
    
    &lt;cfquery name="qryArtists" datasource="cfdocexamples"&gt;
    Select art_id
         , firstname
         , lastname
         , dept_id
         , startdate
         , salary 
      From Artists
     Where art_id = &lt;cfqueryparam cfsqltype="cf_sql_integer" value="#arguments.art_id#"/&gt;
    &lt;/cfquery&gt;
    
    &lt;cfreturn qryArtists/&gt;
  
  &lt;cffunction&gt;
    
&lt;/cfcomponent&gt;
</pre>

Instantiating CFCs
<pre>
&lt;!--- using the cfobject tag ---&gt;
&lt;cfobject name="Employee" type="component" class="cfc.model.Employee"/&gt;

&lt;!--- using the CreateObject function ---&gt;
&lt;cfset Employee = CreateObject("component","cfc.model.Employee")/&gt;
</pre>

Calling Methods From a CFC
<pre>
&lt;pre&gt;
&lt;cfset qryEmployee = Employee.getEmployee(url.emp_id)/&gt;
</pre>