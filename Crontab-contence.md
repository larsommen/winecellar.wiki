`58 6 * * * python /home/pi/vinecellar/statusmail.py <br>
58 3 * * * python /home/pi/vinecellar/morningmail.py <br>
*/20 * * * * python /home/pi/vinecellar/test.py <br>
`

***
Desciption:<br>
Line one ensures that statusmail.py is run every morning at 6:58 am (this is the mail for sys-adm)<br>
Line two ensures that morningmail.py is run every morning at 3:58 am (this is the mail for the owner of the wine cellar)<br>
Third line ensures that the test.py is un every 20 minutes every day of the year (checking for temperature limit breach and humidity limit breach)