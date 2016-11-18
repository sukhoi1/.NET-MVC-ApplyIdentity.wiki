# Apply Identity

* Authentication - validation of credentials provided by users;
* Authorization - restricting access for users who have been authenticated (401 - unauthorized);
* Preserving return url (by adding returnUrl parameter to Get/Post methods, again two params for POST MVC only, not Web.API);
* Cookies - ;
* HttpContext - ;
* OWIN context - ;
* Antiforgery token (MVC, but not Web.API);
* ErrorPage - 404;

![](https://scontent-arn2-1.cdninstagram.com/t51.2885-15/e35/15034826_321517811567296_7951097522850627584_n.jpg?ig_cache_key=MTM4NjUyNzU1MDI0MzM0NTM3NQ%3D%3D.2)

***

* Asp.NET life-cycles: application life-cycle, request life-cycle (request, event).

* Seeding db;

### Not-constructive, general:
* Single factor authorization: usr/psw;
* Two-factor authorization: usr/psw + email/sms code;
* SSO (single sign on): single authorization, but multiple services.