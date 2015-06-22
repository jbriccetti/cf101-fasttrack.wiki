An "include" is a file that is embedded, or "included" within another file. This can be very useful when you want multiple ColdFusion templates to share the same block of code. A typical example might be your website's header and footer. If your website has a consistent header and footer on every page, you could use an include file for each of these.

ColdFusion provides the cfinclude tag for specifying included files.

You cannot specify an absolute URL or file system path for the file to include. You can only use paths relative to the directory of the including page or a directory that is registered in the ColdFusion Administrator Mappings.

Syntax
<pre>&lt;cfinclude template="myinclude.cfm"/&gt;</pre>


Custom Tags

In ColdFusion, you can create your own custom tags, which you can reuse throughout an application. One of the huge benefits of this is that more seasoned developers can hide complex code in custom tags, allowing less advanced developers to use those tags without needing to understand or rewrite the code.

Custom tag templates can contain any code that any other ColdFusion page can contain. Custom tags are similar to cfinclude in that the code for a custom tag goes on a separate ColdFusion page, which is then called by another page.


Syntax
<pre>
&lt;cf_tagname&gt;
</pre>
