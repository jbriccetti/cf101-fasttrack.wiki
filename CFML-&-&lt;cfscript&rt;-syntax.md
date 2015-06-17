<div id="content_main">
                    <h2 style="color:#333333">Introducing the ColdFusion Language</h2> 
                    <div class="code"><p class="pspace">The term <i>ColdFusion Syntax</i> refers to a set of rules that determine how the ColdFusion application will be written by the programmer, and interpreted by the ColdFusion Server.</p>

<p class="pspace">These rules are referred to as the <dfn>ColdFusion Markup Language</dfn> (CFML). CFML is, as the name would suggest, a markup language that programmers need to use when they create a ColdFusion application. It consists of a number of <i>tags</i>. Similar to HTML, these usually consists of an opening tag and a closing tag, and are surrounded by greater than and less than symbols. Closing tags have a forward slash after the less than symbol. ColdFusion tags can also contain one or more attributes.</p>

<p class="codelabel">Tag Syntax</p>
<iframe frameborder="0" src="http://cf.giss.com.br/cms/plugins/codepress/codepress.html?language=html&amp;ts=1434538391421" style="height: 84px; width: 609px; border: 1px solid gray; visibility: hidden; position: absolute;"></iframe><textarea id="cfcontent1_cp" class="codepress html linenumbers-on" style="width: 605px; height: 80px; overflow: auto;" disabled="">&lt;tagname attribute="value"&gt;
  Code/text that is affected by the surrounding tags.
&lt;/tagname&gt;
</textarea> 

<p class="codelabel">ColdFusion Code Example</p>
<iframe frameborder="0" src="http://cf.giss.com.br/cms/plugins/codepress/codepress.html?language=coldfusion&amp;ts=1434538391425" style="height: 84px; width: 609px; border: 1px solid gray; visibility: hidden; position: absolute;"></iframe><textarea id="cfcontent2_cp" class="codepress coldfusion linenumbers-on" style="width: 605px; height: 80px; overflow: auto;" disabled="">&lt;cfoutput query="qryUser"&gt;
  #qryUser.firstname#
&lt;/cfoutput&gt;
</textarea> </div></div>