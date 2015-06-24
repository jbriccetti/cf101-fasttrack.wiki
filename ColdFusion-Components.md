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
&lt;cfobject name="Artists" type="component" class="cfc.model.Artists"/&gt;

&lt;!--- using the CreateObject function ---&gt;
&lt;cfset Artists = CreateObject("component","cfc.model.Artists")/&gt;
</pre>

Calling Methods From a CFC
<pre>
&lt;pre&gt;
&lt;cfset qryArtists = Artists.getArtists(url.art_id)/&gt;
</pre>

Abstract Component 

An Abstract Base Class in object oriented programming is a class that is meant to be extended by sub-classes but is never meant to be instantiated directly. The base class is designed to provide a common interface and set of core functionality to all of its sub-classes. Now, while an abstract base class is not meant to be instantiated directly, often times, it's constructor functionality is part of the core functionality that we want to make available to its sub-classes.

Person.cfc
<pre>
&lt;cfcomponent displayname="Person" hint="I provide the abstract base functionality for Person." output="no"&gt;
     
  &lt;!--- private constructor  ---&gt;
  &lt;cffunction name="Init" access="private" returntype="void" hint="I provide super-constructor functionality for the Person sub-classes." output="no"&gt;
     
    &lt;cfargument name="Name" type="string" required="true" hint="I am the name of this person."/&gt;
     
    &lt;!--- set up instance variables ---&gt;
    &lt;cfset variables.Instance = { Name=arguments.Name } /&gt;
     
    &lt;!--- return void ---&gt;
    &lt;cfreturn/&gt;

  &lt;/cffunction&gt;
     
  &lt;cffunction name="GetName" access="public" returntype="string" hint="I return the person name." output="no"&gt;
    &lt;cfreturn variables.Instance.Name /&gt;
  &lt;/cffunction&gt;
     
&lt;/cfcomponent&gt;
&lt;/pre>

GeneratedPerson.cfc
<pre>
&lt;cfcomponent displayname="GeneratedPerson" extends="Person" hint="I am a gendered Person." output="no"&gt;

  &lt;cffunction name="Init" access="public" returntype="any" hint="I return an initialized component." output="no"&gt;
     
    &lt;cfargument name="Name" type="string" required="true" hint="I am the name of this person."/&gt;
    &lt;cfargument name="Gender" type="string" required="true" hint="I am the gender of this person."/&gt;
     
    &lt;!--- call base component constructor ---&gt;
    &lt;cfset super.Init(arguments.Name)/&gt;
     
    &lt;!--- set up instance variables ---&gt;
    &lt;cfset variables.Instance.Gender = arguments.Gender/&gt;
     
    &lt;!--- return this reference ---&gt;
    &lt;cfreturn this/&gt;

  &lt;/cffunction&gt;

  &lt;cffunction name="GetGender" access="public" returntype="string" hint="I return the person gender." output="no"&gt;
    &lt;cfreturn variables.Instance.Gender/&gt;
  &lt;/cffunction&gt;
  &lt;/cfcomponent&gt;
</pre>