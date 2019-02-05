The system is made to track temperature and humidity in a wine cellar 24/7.

It will pull temperature and humidity from a Bosch bme280 sensor every 20 minutes and create a mail on error and send this mail to the sys-admin (set up in a config-file).

Every morning it will send a "I am alive"-mail to the owner and subsequently a status-mail to the sys-admin (who will also be bcc-ed on the "I am alive"-mail).

The system logs every pulled temperature to a log-file.