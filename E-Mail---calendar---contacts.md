After careful consideration concerning E-Mail, calender and contact setup, Munen went for atmailcloud.com - it has a modern interface and implements all three using standard protocols so that no client is at any disadvantage.

Account see [Wiki](Accounts#groupware).

### Webmail

http://webmail.voicerepublic.com/

### Setup for all devices

https://voicerepublic.atmailcloud.com/index.php/index/activate/email/admin/

### Setup for Android

Email (IMAP) is piece of cake.

#### CalDAV

 * Install [Caldav Sync Free Beta](https://play.google.com/store/apps/details?id=org.gege.caldavsyncadapter)
 * Go to "Settings > Add Account > CalDav Sync Adapter" 
 * Enter you credentials
   * User: xxx@voicerepublic.com
   * Password: your webmail password (see below)
   * URL: http://voicerepublic.atmailcloud.com:8008
   * Account name: xxx@voicerepublic.com
 * Go to "Calendar > Settings > Add Account", select CalDav Sync Adapter.
 * Go to "Calendar > Settings > xxx@voicerepublic.com", check sync.

<img src='images/screenshot_2013-12-19-17-09-58.png' width='200' />
<img src='images/screenshot_2013-12-19-17-11-40.png' width='200' />
<img src='images/screenshot_2013-12-19-17-11-22.png' width='200' />

## Setup new user

 * http://voicerepublic.atmailcloud.com/index.php/admin/index
 * Login to this user and change time zone in settings to Europe/Zurich

### Setup calendar / contacts

 * Server: voicerepublic.atmailcloud.com
 * User: username given in atmailcloud admin interface
 * Password: password given in atmailcloud admin interface

### Initial users:

    ole@voicerepublic.com, Ole, Kretschmann, Uashoh3I
    munen@voicerepublic.com, Munen Alain M., Lafon, Etahs8pe
    phil@voicerepublic.com, Phil, Hofmann, Ainik9qu
    patrick@voicerepublic.com, Patrick N., Frank, ietiey1D
    martin@voicerepublic.com, Martin, Meyer, daihai9N
    tobias@voicerepublic.com, Tobias, von Glenck, yooriPh3
    reka@voicerepublic.com, Reka, Balogh, 7mw40pas


    jss@voicerepublic.com, Jérôme, Sprenger Sèvegrand, yee6ooWo

### DNS Configuration

    @                        IN MX 10   mx-a.atmailcloud.com.
    @                        IN MX 20   mx-b.atmailcloud.com.
    webmail                  IN CNAME   web-a.atmailcloud.com.