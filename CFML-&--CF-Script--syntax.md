The term _ColdFusion Syntax_ refers to a set of rules that determine how the ColdFusion application will be written by the programmer, and interpreted by the ColdFusion Server.
These rules are referred to as the ColdFusion Markup Language (CFML). CFML is, as the name would suggest, a markup language that programmers need to use when they create a ColdFusion application. It consists of a number of tags that all begin with &lt;cf. Similar to HTML, these tags consist of an opening tag and a closing tag and contain any number of attributes and attribute values.

Tag Syntax
<pre>&lt;tagname attribute="value"&gt;
  Code/text that is affected by the surrounding tags.
&lt;/tagname&gt;
</pre> 

ColdFusion Code Example
<pre>&lt;cfoutput query="qusers"&gt;
  #qusers.firstname#
&lt;/cfoutput&gt;
</pre>

ColdFusion supports (2) version of code format. CFML (ColdFusion Markup Language) and CFScript (a more traditional ECMA scripting format like other programming languages.

Setting a variable in CFML
<pre>&lt;cfset var1 = "hello world" &gt;
</pre>
Setting a variable in CFscript
<pre>&lt;cfscript&gt;
 var1 = "hello world";
&lt;/cfscript&gt;
</pre>
