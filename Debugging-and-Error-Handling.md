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