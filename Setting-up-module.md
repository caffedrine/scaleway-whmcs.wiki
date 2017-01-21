### 1. Download files from GitHub and upload them to **whmcs_root/modules/servers/scaleway**

At the end, that directory should look like the following: 

![Scaleway WHMCS](https://s27.postimg.org/ymecoimkj/image.png)

### 2. WHMCS Configurations
===================================

Now you have to configure the module inside your WHMCS Admin Panel. 

2.1. Go to **Setup >> Product/Services >> Product/Services >> Create a New Product** and select the following:

> Product Type: Dedicated/VPS Server

> Product Group: Anything you wants

> Product Name : Name  // this is visible to clients.

**then "Continue"**.

2.2. Go to tab "Module Settings".

2.3. Now we'll have to complete the following 5 fields:


**Token** field: 
----------------------------------------
This field should be filled with the secret token provided by Scaleway. This is used to grant access to APIs.

You'll find it at: https://cloud.scaleway.com/#/credentials?zoneId=par1

It the table is empty, then create a new one by clicking on the "Create new token" button.

It should have the following format: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx


**Commercial type** field:
----------------------------------------
This is a dropdown menu with the following options:
>             'C1' => 'C1 - ARM_4DC_2GB',
>             'C2S' => 'C2S - x86_4DC_8GB',    //Dedicated Servers
>             'C2M' => 'C2M - x86_8DC_16GB',
>             'C2L' => 'C2L - x86_8DC_32GB',
>             'VC1S' => 'VC1S - x86_2SC_2GB',  //VPS Servers
>             'VC1M' => 'VC1M - x86_4SC_4GB',
>             'VC1L' => 'VC1L - x86_6SC_8GB',

Those are provided by Scaleway:

![](https://s24.postimg.org/8k52dvhz9/image.png)

Please note that you'll have to create a new product for every Server type you and to provide.

**Admin username** field:
----------------------------------------
In order to update data inside WHMCS Panel, the module require the username of an active with full privileges administrator (Check WHMCS API docs if you want to understand more). So, fill this field with an active administrator nickname.

**IPv6** field:
----------------------------------------
Check this if you want to enable IPv6 on the selected product.
PS: Check Scaleway to see if it is supported for selected Commercial Type desired.

**Scaleway SSH Key (Putty format [.ppk])** field:
----------------------------------------
This field should be filled in the following format:

> `PuTTY-User-Key-File-2: ssh-rsa
> Encryption: none
> Comment: ScaleWay
> Public-Lines: 6
> AAAAB3NzaC1yc2EAAAABJQAAAQEAzacjaGdQVnmuNDNtGI8xT+xGAHb
> .........................................................
> 1fIKv9JwqKZwyBc3oDDvnjq4IBDFuszNOlricjNWMpL4JAeEZQ==
> Private-Lines: 14
> AAABACFZX7AQwPkODdzhgu2f4DmlUco5caNyHFNpuwHvfFaB/eVRToEE9
> ..........................................................
> L/s2xmUkxcxyop+MmKAn/nTm1k4NO3cZa9S3O9QYuYglCA==
> Private-MAC: affe529e88b4b974cc6ee321737fd47c7208c720`

What is this field for? As you may know, the new servers created by Scaleway does not have a root password set; so you can only login with a SSH Key, actually this is the SAME ssh key. Assuming that you want to resell this server, you may not want to create all servers with same SSH key then send same SSH Key to different clients. So, this script login to server, remove old SSH Key and setup a new random password. This option should work on all Debian based distributions. I have not tested for the others...

PS: The key should be set on Scaleway control panel too. Otherwise it will not work.

PS2: The module works even with this field empty and the server would then be accessible via SSH key you set on Scaleway credentials section.

2.4 Now you'll have to go to "Custom Fields" Tab:

Create three custom fields with exactly the following configuration:

![](https://s24.postimg.org/kmaexh0jp/image.png)

PS: This is important, please make sure you filled custom fields with **EXACTLY SAME NAME**.

The "Operating system" field allow client to select desired server distribution. For now, that field have to be updated manually, periodically as Scaleway may add/remove new/old distributions.

You may wonder where to pick options for dropdown menu.

I will explain later, for now fill with the following distributions (updated 2017-01-20), based on architecture you selected on step 2.3 (given by commercial type):

ARM:
`Ubuntu Xenial (16.04 latest),Ubuntu Precise (12.04),Ubuntu Yakkety (16.10 latest),Ubuntu Wily (15.10),Ubuntu Trusty (14.04),Cozy Cloud (beta),Webmin 1.820,Docker 1.12.2,Image Builder 1.4.3,Docker 1.12.1,Archlinux,Cozy Cloud,LEMP - Nginx+PHP+MySQL,CentOS 7 (beta),GOGS 0.9.13,Docker 1.11.1,Docker 1.10.0,Prestashop 1.6.1.5,OpenVPN`

X86_64: 
`Ubuntu Precise (12.04),Ubuntu Trusty (14.04),Ubuntu Yakkety (16.10 latest),Ubuntu Wily (15.10),Ubuntu Xenial (16.04 latest),Cozy Cloud (beta),Webmin 1.820,Image Builder 1.4.3,Docker 1.12.2,Docker 1.12.1,Cozy Cloud,LEMP - Nginx+PHP+MySQL,Mattermost 3,CentOS 7 (beta),Dokku,GOGS 0.9.13,Docker 1.11.1,Docker 1.10.0,Prestashop 1.6.1.5,OpenVPN`

EDIT: Bug solved! Now you can fetch full list!

Now you should be done!

## How to fetch distributions list?

In order to do this, you'll have to add a product (you just created above) to a test client. Then go to Products/Services and you'll have something like this:

![](https://s28.postimg.org/cqinie31p/image.png)

And then use the buttons shown by red border.

The result will be provided as an error module but this is fine!

Now copy that list (without last comma) and paste on the "Operating system" custom field you've just created at step 2.4