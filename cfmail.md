Sends an e-mail message that optionally contains query output, using an SMTP server.

<pre> 
&lt;cfif IsDefined("form.mailto")&gt;
    &lt;cfif form.mailto is not "" AND form.mailfrom is not "" AND form.Subject is not ""&gt;
        &lt;cfmail to = "#form.mailto#" from = "#form.mailFrom#" subject = "#form.subject#"&gt; 
                This message was sent by an automatic mailer built with cfmail: 
                = = = = = = = = = = = = = = = = = = = = = = = = = = = 
                #form.body# 
        &lt;/cfmail&gt;     
        &lt;h3&gt;Thank you&lt;/h3&gt;
        &lt;p&gt;Thank you, &lt;cfoutput>#mailfrom#: your message, #subject#, has been sent to 
            #mailto#&lt;/cfoutput&gt;.&lt;/p&gt; 
    &lt;/cfif&gt;     
&lt;/cfif&gt; 
&lt;p&gt;
&lt;form action = "cfmail.cfm" method="POST"&gt; 
    TO: &lt;input type = "Text" name = "MailTo"&gt; 
    FROM: &lt;input type = "Text" name = "MailFrom"&gt; 
    SUBJECT:     &lt;input type = "Text" name = "Subject"&gt; 
    &lt;hr&gt; 
    MESSAGE BODY: 
    &lt;textarea name ="body" cols="40" rows="5" wrap="virtual"&gt;&lt;/textarea&gt; 
    &lt;!--- Establish required fields. ---&gt;
    &lt;input type = "hidden" name = "MailTo_required" value = "You must enter a recipient"&gt; 
    &lt;input type = "hidden" name = "MailFrom_required" value = "You must enter a sender"&gt; 
    &lt;input type = "hidden" name = "Subject_required" value = "You must enter a subject"&gt; 
    &lt;input type = "hidden" name = "Body_required" value = "You must enter some text"&gt; 
    &lt;p&gt;&lt;input type = "Submit" name = ""&gt;&lt;/p&gt; 
&lt;/p&gt;
&lt;/form&gt;
</pre>