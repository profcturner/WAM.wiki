You will probably wish to ensure some functionality runs automatically. An entry can be placed into /etc/cron.d like so:

    # cron.d entry for WAM

    # Minute Hour dow mon dow year user group cmd

    # Send task teminders on Monday morning
    0 7 * * 1 * www-data /usr/bin/python3 /usr/local/share/WAM/manage.py email_reminders

    # Send utgent ones on other week days
    0 7 * * 2-5 * www-data /usr/bin/python3 /usr/local/share/WAM/manage.py email_reminders --urgent-only