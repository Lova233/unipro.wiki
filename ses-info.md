The domain universita.tech has been added to the list of Verified Identities with a Status of "pending verification". Further action is needed to complete verification of this domain. See details below.
To complete verification of universita.tech, you must add the following TXT record to the domain's DNS settings:
Domain Verification Record
A TXT record is a type of DNS record that provides additional information about your domain. The procedure for adding TXT records to your domain's DNS settings depends on who provides your DNS service. For general information, see Amazon SES Domain Verification TXT Records. 

NOTE: If your DNS provider does not allow underscores in record names, you can omit _amazonses from the record name. To help you easily identify this record within your domain's DNS settings, you can optionally prefix the record value with amazonses:
Name
Type
Value
_amazonses.universita.tech
TXT
LguKdqQ95c4gWjt6ZqaUtdXbvSag1B7mWu9dzJxuiuo=
To enable DKIM signing for your domain (optional but recommended), you must add the following CNAME records to your domain's DNS settings:
DKIM Record Set
After you successfully add these CNAME records to your domain's DNS settings, Amazon SES will automatically detect the records and allow DKIM signing at that time. Verification of those records may take up to 72 hours. 

NOTE: Unlike for domain verification, you cannot omit the underscore from _domainkey because the underscore is required by RFC 4871.
Name
Type
Value
2jm2lrrgj2vktvlunwhgfb2fg2uddbdq._domainkey.universita.tech
CNAME
2jm2lrrgj2vktvlunwhgfb2fg2uddbdq.dkim.amazonses.com
zghxo2x53tl4kj56rt3bbs3ybqdlkrf3._domainkey.universita.tech
CNAME
zghxo2x53tl4kj56rt3bbs3ybqdlkrf3.dkim.amazonses.com
57t27dnbvycn5lgkmqdjpqznz6lbdtlv._domainkey.universita.tech
CNAME
57t27dnbvycn5lgkmqdjpqznz6lbdtlv.dkim.amazonses.com
Download Record Set as CSV ››
The following additional step applies to email receiving ONLY:
To automatically route your domain’s incoming mail to Amazon SES, add the following MX record to your domain’s DNS settings:
Email Receiving Record
The MX record for your domain tells email senders which mail server to contact to deliver your mail. For more information, see Publishing an MX Record for Amazon SES Email Receiving. 

IMPORTANT: If you do not want to receive email through Amazon SES, you should NOT change your existing MX record (if you have one).
Name
Type
Value
universita.tech
MX
10 inbound-smtp.eu-west-1.amazonaws.com
Amazon Route 53 Customers
Because you are an Amazon Route 53 customer, you can create the new records automatically.
Cl