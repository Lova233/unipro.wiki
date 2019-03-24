# Gsuite

Gsuite require record creation to properly redirect email to the domain inbox.

```
Name: universita.tech
Type: Mx
Value: 
   1 ASPMX.L.GOOGLE.COM.
   5 ALT1.ASPMX.L.GOOGLE.COM.
   5 ALT2.ASPMX.L.GOOGLE.COM.
   10 ALT3.ASPMX.L.GOOGLE.COM.
   10 ALT4.ASPMX.L.GOOGLE.COM.
```


# AWS SES
Ses verification required few records creation to properly verify the domain identity.

The domain universita.tech has been added to the list of Verified Identities with a Status of "pending verification". 

To complete verification of universita.tech,a TXT record has been added to the domain's DNS settings:

```
Name: _amazonses.universita.tech
Type: TXT
Value: LguKdqQ95c4gWjt6ZqaUtdXbvSag1B7mWu9dzJxuiuo=
```

Note 
> A TXT record is a type of DNS record that provides additional information about your domain. The procedure for adding TXT records to your domain's DNS settings depends on who provides your DNS service. For general information, see Amazon SES Domain Verification TXT Records. 


### DKIM signing
DKIM signing for your domain (optional), required to add the following CNAME records to our domain's DNS settings:

```
Name: 2jm2lrrgj2vktvlunwhgfb2fg2uddbdq._domainkey.universita.tech.
Type: CNAME
Value: 2jm2lrrgj2vktvlunwhgfb2fg2uddbdq.dkim.amazonses.com

Name: 57t27dnbvycn5lgkmqdjpqznz6lbdtlv._domainkey.universita.tech.
Type: CNAME
Value: 57t27dnbvycn5lgkmqdjpqznz6lbdtlv.dkim.amazonses.com

Name: zghxo2x53tl4kj56rt3bbs3ybqdlkrf3._domainkey.universita.tech.
Type: CNAME
Value: zghxo2x53tl4kj56rt3bbs3ybqdlkrf3.dkim.amazonses.com
```

Amazon SES will automatically detected the records and allowed DKIM signing at that time. 
NOTE 
> Verification of those records may take up to 72 hours. 


### Email receiving (ONLY)

To automatically route domain’s incoming mail to Amazon SES, the following MX record should be added to our domain’s DNS settings:

```
Name: universita.tech
Type: MX
Value: 10 inbound-smtp.eu-west-1.amazonaws.com
```

The MX record for your our domain tells email senders which mail server to contact to deliver the mail. 

IMPORTANT: to not receive email through Amazon SES, existing MX record (if any) should be left as is.

