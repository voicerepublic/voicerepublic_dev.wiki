Please find the least secret credentials on [Dropbox](https://www.dropbox.com/home/voicerepublic_public/accounts?preview=Accounts.txt)

## Testfairy

```
https://app.testfairy.com/
Email tech@voicerepublic.com
Password itee0koxaevahpe8

API key e79b25f93ab4c1f24a2e030b7db7e208197b2017
App Token 557d6dfa549be781b67307f49c47eab447a7e549
```

## Office Wifi "stream it or die"

    Password: f82847f82847

## Design related stuff

### Fonts

#### webtype.com

    user: tech@voicerepublic.com
    pass: Kj>WPf)MX9Hp9qE8z.

### Icons

We use **SVG symbols** for the icons. All icons can be found here: [voicerepublic.com/pages/icons](http://voicerepublic.com/pages/icons).

A **Grunt** task has been set up in the repository to convert SVG files into the correct symbol markup and add it to the icons partial:

Inside the root directory of the project, run

`grunt`

Any SVG file added to **lib/svg** will be processed and can be referred to by the various helpers, i.e. inside Rails HAML:

`icon 'megaphone'` 

or 

`naked_icon 'megaphone'`

