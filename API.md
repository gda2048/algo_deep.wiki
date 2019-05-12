# Welcome to the algolearn wiki!<br>
## API
### _/api/auth/password/reset/_ - to reset a password
#### _A user will get smth like this on the email:_
> _[12/May/2019 18:01:37] "GET / HTTP/1.1" 200 9599_<br>
> _Content-Type: text/plain; charset="utf-8"_<br>
> _MIME-Version: 1.0_<br>
> _Content-Transfer-Encoding: 7bit_<br>
> _Subject: Password reset on example.com_<br>
> _From: webmaster@localhost_<br>
> _To: goncharovdma@gmail.com_<br>
> _Date: Sun, 12 May 2019 18:01:59 -0000_<br>
> _Message-ID: <155768411930.5861.14482023676421338933@gda2048-X541UJ>_<br>
> _You're receiving this email because you requested a password reset for your user account at example.com._<br>
> _Please go to the following page and choose a new password:_<br>
> _http://example.com/reset/MQ/569-2b3f5e65a3c317be583f/_<br>
> _Your username, in case you've forgotten: gda2048_<br>
> _Thanks for using our site!_<br>
> _The example.com team_<br>

There we get uid and token which is important when we make **/api/auth/password/reset/confirm/**


### /api/auth/registration/ - to check in:
#### _A user will get smth like this on the email:_

> _Content-Type: text/plain; charset="utf-8"<br>_
> _MIME-Version: 1.0<br>_
> _Content-Transfer-Encoding: 7bit<br>_
> _Subject: [example.com] Please Confirm Your E-mail Address<br>_
> _From: webmaster@localhost<br>_
> _To: vickyvdo4@gmail.com<br>_
> _Date: Sun, 12 May 2019 18:22:01 -0000<br>_
> _Message-ID: <155768532103.5861.2330772244184709358@gda2048-X541UJ><br>_
> _Hello from example.com!<br>_
> _You're receiving this e-mail because user vickyvdo has given yours as an e-mail address to connect their account.<br>_
> _To confirm this is correct, go to http://127.0.0.1:8000/api/auth/registration/account-confirm-email/MQ:1hPt6n:1_vOe_SZ6Qdvs8WmgFZlTk3m998/<br>_
> _Thank you from example.com!<br>_
> _example.com<br>_

Then we get key which is important when we make **/api/auth/registration/verify-email/**