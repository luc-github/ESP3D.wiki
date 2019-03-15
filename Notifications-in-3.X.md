Notifications in 3.X use 2 commands:   
To setup the parameters:

* Set/Get Notification settings
[ESP610]type=<NONE/PUSHOVER/EMAIL/LINE> T1=<token1> T2=<token2> TS=<Settings> [pwd=<admin password>]
Note:
- Get will give type and settings only, not the protected T1/T2
- Depending of notification supplier the parameters changes

To send message:

* Send Notification
[ESP600]msg [pwd=<admin password>]

Here the possible notifications:
* [Line Notification](https://github.com/luc-github/ESP3D/wiki/Line) (https://line.me) Free
* [Pushover Notification](https://github.com/luc-github/ESP3D/wiki/Pushover) (https://pushover.net/) not Free
* [Email using SMTP and HTTPS](https://github.com/luc-github/ESP3D/wiki/Email_and_SMTP) Free
