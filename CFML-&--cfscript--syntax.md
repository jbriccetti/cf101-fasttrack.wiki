
                    <h2>Introducing the ColdFusion Language</h2> 
                    <div class="code"><p class="pspace">The term <i>ColdFusion Syntax</i> refers to a set of rules that determine how the ColdFusion application will be written by the programmer, and interpreted by the ColdFusion Server.</p>

<p class="pspace">These rules are referred to as the <dfn>ColdFusion Markup Language</dfn> (CFML). CFML is, as the name would suggest, a markup language that programmers need to use when they create a ColdFusion application. It consists of a number of <i>tags</i> that all begin with &lt;cf. Similar to HTML, these tags consist of an opening tag and a closing tag and contain any number of attributes and attribute values.</p>

<p class="codelabel">Tag Syntax</p>
<pre>&lt;tagname attribute="value"&gt;
  Code/text that is affected by the surrounding tags.
&lt;/tagname&gt;
</pre> 

<p class="codelabel">ColdFusion Code Example</p>
<pre>&lt;cfoutput query="qusers"&gt;
  #qusers.firstname#
&lt;/cfoutput&gt;
</pre> </div>