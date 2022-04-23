Having a mirror is great, having statistics on how used it is is even better ;)

This is for Debian with Apache.

# Installation of GoAccess
Run:

`sudo apt install goaccess`

## Anonymization
I strongly recommend to anonymize the IPs of your visitors for privacy.

To do this, simply update the GoAccess conf file.

`nano /etc/goaccess/goaccess.conf`

Look for (CTRL+W) and anonymize-ip, uncomment it and set it as true


# Set up GoAccess to read your log files
## Configure your virtualhost to split logs
You can easily split the logs to understand what's going on for domain.tld/Project1, domain.tld/Project2. ...

To do so, update your mirror vhost:

`nano /etc/apache2/sites-available/mirror.conf`

Add the following:

```
### Full Mirror logs
CustomLog /var/log/apache2/mirrorlog/fullmirror.log combined

### Split by projects
SetEnvIf Request_URI "^/Antergos/.*$" Antergos
CustomLog /var/log/apache2/mirrorlog/Antergos.log combined env=Antergos
```

Repeat the 2 previous lines for each of your project and restart apache.

`service apache2 restart`

## Set hourly refresh of your stats
To do so, you simply have to set up a cron task.

`crontrab  -e`

and add
```
0 * * * * goaccess -f /var/log/apache2/mirrorlog/fullmirror.log --log-format=COMBINED -o /media/Stockage/Mirrors/Stats/Combined.html
0 * * * * goaccess -f /var/log/apache2/mirrorlog/Antergos.log --log-format=COMBINED -o /media/Stockage/Mirrors/Stats/Antergos.html
```
add as many line as you have projects.

Voila, that's it.
Make the the output file (html) is served by your web server (apache)