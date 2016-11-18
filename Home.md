# Apply Identity

* Authentication - validation of credentials provided by users;
* Authorization - restricting access for users who have been authenticated (401 - unauthorized);
* Preserving return url (by adding returnUrl parameter to Get/Post methods, again two params for POST MVC only, not Web.API);
* Cookies - ;
* HttpContext - ;
* OWIN context - ;
* Antiforgery token (MVC, but not Web.API);
* ErrorPage - 404;

![](https://www.instagram.com/p/BM973X3jBPf/?taken-by=sukhoi_1)

***

* Asp.NET life-cycles: application life-cycle, request life-cycle (request, event).

* Seeding db;

### Not-constructive, general:
* Single factor authorization: usr/psw;
* Two-factor authorization: usr/psw + email/sms code;
* SSO (single sign on): single authorization, but multiple services.