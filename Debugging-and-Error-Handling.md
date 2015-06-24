Error Handling With cftry and cfcatch

You can use ColdFusion's cftry tag in conjunction with the cfcatch tag to "catch" the error before the user sees it, and display a more user friendly message to the user.
How this works is, once you identify high risk code, you nest that code inside the <cftry></cftry> tags. Then, just below the high risk code (but before the closing cftry tag, you insert <cfcatch></cfcatch> tags. In between these cfcatch tags, you specify what needs to take place if there's an error.

<pre>
&lt;cftry&gt;
  &lt;cfquery datasource="SomeUnavailableDsn" name="qryUsers"&gt;
    Select FirstName 
      From individual
  &lt;/cfquery&gt;
  &lt;cfcatch type="any"&gt;
    Apologies, an error has occurred. Please try again later.
  &lt;/cfcatch&gt;
&lt;/cftry&gt;
</pre>

| Exception Name| Description    |
| ------------- |:-------------:|
|Application| These errors can occur if you call a component that doesn't exist or if there's a problem with accessing it. |
|Database|These are errors that occur from a database call.|
|Security|Errors related to Sandbox Security.|
|Object|Errors resulting from a call to an object such as COM, CORBA, or Java objects.|
|MissingInclude|Errors resulting from a call to a missing include file or custom tag (i.e. called from a cfinclude or cfmodule tag.|
|Template|Errors resulting from a call to a missing template. Similar to the MissingInclude error.|
|Expression|Errors resulting from an invalid expression. This includes errors resulting from attempting to use a variable that doesn't exist.|
|Lock|Errors resulting from the cflock tag. Either the lock timed out, or it couldn't be created. Note: To receive this error, the cflock tag needs to have ThrowOnTimeout="yes".|
|SearchEngine|Errors resulting from the cfsearch, cfindex, or cfcollection tags.|
|Any|Using this value catches all of the above errors.|