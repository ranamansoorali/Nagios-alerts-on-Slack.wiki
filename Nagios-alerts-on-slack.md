
# To receive nagios alerts on slack you need to 

Create a channel in the slack and then goto Apps/add an app.

![image](https://github.com/ranamansoorali/Nagios-alerts-on-Slack/assets/50435115/04cdefc9-9443-42bb-a791-9da286355716)

Add nagios app in your slack.

![image](https://github.com/ranamansoorali/Nagios-alerts-on-Slack/assets/50435115/f1551b50-a89b-47c1-abab-07d0345adcd3)

All the instructions are given there when you add the app nagios. 

Use of the Nagios integration requires installing and configuring our Nagios plugin. To do so, follow these steps:

Install the necessary perl modules with:` sudo apt-get install libwww-perl libcrypt-ssleay-perl `

Now downlad the plugin 

`wget https://raw.github.com/tinyspeck/services-examples/master/nagios.pl`

`cp nagios.pl /usr/local/bin/slack_nagios.pl`

`chmod 755 /usr/local/bin/slack_nagios.pl`

You can download and keep the plugin wherever you want but you need to provide the path of this pl script in your **command.cfg** file.
Now open the pl script and add your
 
**my $opt_domain = "your team domain"; # Your team's domain**

**my $opt_token = "your token from nagios service page"; # The token from your Nagios services page**

Now next step is to create a nagios.cfg file in your objects usually at `/etc/nagios/objects` or at `/usr/local/nagios/etc/objects`. You can also the add the following content in any other cfg file like commands.cfg and contacts.cfg. But it's better to create a new cfg file having content.

![image](https://github.com/ranamansoorali/Nagios-alerts-on-Slack/assets/50435115/2e7cf78c-54d0-4cc1-9a14-6198d6c0e165)

If you're using nagios core you need to modify the command by providing it a few additional parameters like this:

` command_line /usr/local/bin/slack_nagios.pl -field slack_channel=#alerts -field HOSTALIAS="$HOSTNAME$" -field SERVICEDESC="$SERVICEDESC$" -field SERVICESTATE="$SERVICESTATE$" -field SERVICEOUTPUT="$SERVICEOUTPUT$" -field NOTIFICATIONTYPE="$NOTIFICATIONTYPE$" `

Tell Nagios to use your new Slack contact group by editing your Nagios contacts.cfg. Look for the "admins" contactgroup and add slack as a member. Like so:
![image](https://github.com/ranamansoorali/Nagios-alerts-on-Slack/assets/50435115/2ae33d66-2980-4df4-82d9-182dd1a440e9)

Slack alerts should be configured now. You can test it manually by command line goto the path where your pl script is located and execute command:

`./slack_nagios.pl -field slack_channel=#alerts -field HOSTALIAS="$HOSTNAME$" -field SERVICEDESC="$SERVICEDESC$" -field SERVICESTATE="$SERVICESTATE$" -field SERVICEOUTPUT="$SERVICEOUTPUT$" -field NOTIFICATIONTYPE="$NOTIFICATIONTYPE$"`

Give dummy values to above all the parameters and you should be receiving alerts on slack. You can also test in manually by stopping a service that you're already monitoring in your Nagios. 

NOTE: Sometimes alerts might take some time. You can look into the template.cfg where the notification intervals are set you can change the value to 1 minute to receive instant alerts. 





