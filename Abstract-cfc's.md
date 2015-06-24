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
</pre>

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