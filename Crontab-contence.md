`58 6 * * * python /home/pi/winecellar/statusmail.py`\
`55 3 * * * python /home/pi/winecellar/plotTodaysData.py` \
`58 3 * * * python /home/pi/winecellar/morningmail.py`\
`*/20 * * * * python /home/pi/winecellar/test.py`\
`59 23 * * 0 python /home/pi/winecellar/sendweeklylog.py`\
`#`


***
Desciption:

Line one ensures that statusmail.py is run every morning at 6:58 am 
* (this is the mail for sys-adm)

Line two ensures creation of today.png (plot of last 24 hours) at 3:55 (before morningmail is sent)
* (used in morningmail.py)

Line three ensures that morningmail.py is run every morning at 3:58 am 
* (this is the mail for the owner of the wine cellar)

Third line ensures that the test.py is un every 20 minutes every day of the year 
* (checking for temperature limit breach and humidity limit breach)

Fourth line ensures that log is sent to sys-admin once every week

Final line (the #) is needed as an 'empty' line for crontab to work