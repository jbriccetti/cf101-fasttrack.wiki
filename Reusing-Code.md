An "include" is a file that is embedded, or "included" within another file. This can be very useful when you want multiple ColdFusion templates to share the same block of code. A typical example might be your website's header and footer. If your website has a consistent header and footer on every page, you could use an include file for each of these.

ColdFusion provides the cfinclude tag for specifying included files.

Syntax
<pre>&lt;cfinclude template="myinclude.cfm"/&gt;</pre>