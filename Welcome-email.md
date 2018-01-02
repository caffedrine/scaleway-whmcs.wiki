This is an email template for WHMCS, use this if you want to send an email with server details right after the order is made and server is created.

1. Go to *Setup* (main menu under admin panel) >> *Email Templates* 

2. Now create a template with a suggestive *Unique Name* (e.g. VPS Welcome) in category "Product/Service".

Use the following template or create your own:

```
Dear {$client_name},

PLEASE PRINT THIS MESSAGE FOR YOUR RECORDS - PLEASE READ THIS EMAIL IN FULL.

We are pleased to tell you that the server you ordered has now been set up and is operational.

Server Details
=============================
Server ID    : {$service_id}
Server type : {$service_product_name}
ServerName: {$service_domain}

The IP address and the other server details are available in our control panel.
Full server details: https://{$company_domain}/clientarea.php?action=productdetails&id={$service_id}

SSH Access Information
=============================
Login User: {$service_username}
Login Password: {$service_password}

You can access your server using a free simple SSH client program called Putty located at:
http://www.securitytools.net/mirrors/putty/

{$signature}
```

3. Now go to *Setup* >> *Product/Services* >> *Product/Services*

Now edit your product and select as "Welcome email" the template you have just created!

![](https://s14.postimg.org/lhqoq3ypt/image.png)
