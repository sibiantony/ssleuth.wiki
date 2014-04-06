Starting from version 0.2.3 SSleuth supports configuring how the rating is calculated. So why configure it ? why not just use it as is ? If you are an advanced user who knows how and what to look for, then perhaps you can make use of this. Or else, it better be left as is. 
Secondly, these ratings are subject to change in future. It is more of research interest and not by any means final. I would welcome community feedback on how they'd tweak the ratings. 

## Quick hands-on
As a quick example, if you like to make SSleuth behave like the way Firefox does : Set cipher suite rating to 0.0, PFS to 0.0, Extended validation 2.0, Firefox status to 8.0 and certificate state to 0.0). This would make bring up a 'blue' status for all sites with a valid certificate + encryption, and a 'green' status for those with extended validation.

## Default ratings
The way the overall ratings are arrived at is like this : For each of the five parameters (Cipher suite, Perfect forward secrecy, connection status from Firefox, certificate status and presence of an extended validation in certificate), 'weights' are applied to calculate the ratings. The default weights are - 

* Cipher suite  - 5.0/10
* PFS - 2.0/10
* Firefox status - 1.0/10
* Certificate status - 1.0/10
* EV certificate - 1.0/10

