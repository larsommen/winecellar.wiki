`58 6 * * * python /home/pi/vinecellar/statusmail.py 
58 3 * * * python /home/pi/vinecellar/morningmail.py 
*/20 * * * * python /home/pi/vinecellar/test.py 
`

***
Desciption:
Line one ensures that statusmail.py is run every morning at 6:58 am (this is the mail for sys-adm)
Line two ensures that morningmail.py is run every morning at 3:58 am (this is the mail for the owner of the wine cellar)