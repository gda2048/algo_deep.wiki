# Welcome to the algolearn wiki!<br>
## API
### _/api/auth/password/reset/_ - to reset a password
A user will get smth like this on the email:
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

There we get uid and token which is important when we make /api/auth/password/reset/confirm/

