Currently Voicerepublic is using Atmail as its email hoster.

If you have some infrastructure or MUA _sending_ email as some@voicerepublic.com then you *have* to add that as a real user in Atmail. Only creating an alias is *not* enough, as Atmail will _refuse_ emails _from_ users that are _not_ real user accounts.

If you have some infrastructure sending email as nonsense@voicerepublic.com anyway you can _still_ have that email sender address rewritten by postfix. On the server, that's sending the mail do the following:

    # echo "nonsense mail@voicerepublic.com" >> /etc/postfix/sender_canonical
    # postmap /etc/postfix/sender_canonical

The "postmap" command will create the file /etc/postfix/sender_canonical.db. Note that we allready rewrite a few addresses, notably:

    voicerepublic-staging:~# cat /etc/postfix/sender_canonical
    # rewrite envelopes coming from root, monit etc. to mail@voicerepublic.com
    root mail@voicerepublic.com
    monit mail@voicerepublic.com
    nagios mail@voicerepublic.com
    ci mail@voicerepublic.com

Finally unless you do not want your changes to survice the next cdist run, you'll want to add your changes to the cdist configuration (see https://github.com/munen/voicerepublic_dot_cdist/blob/master/type/__voicerepublic_mailserver/files/sender_canonical)
