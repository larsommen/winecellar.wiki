customer_mail:<costomer@domain.some>
customer_name:<Name in plain text>
bcc:<admin@domain.some>
from_address:<gmail@gmail.com (the address used for sending mails)>
title:<what is the place called unicode>
subj_title:<what is the place called plain text>
short_title:<what is the place called without your or din>
id:<some identifying name of choice>
temp_limit:26
humit_limit:75
setoff_temp:0
setoff_hum:1
--- marks end of the file

temp_limit is the max temperature after witch alarms will be sent
humit_limit the same for humidity
setoff_temp - how much too high is the temperature measurement compared to actual (0 if no offset)
setoff_temp - as with temperature but in percentage - eg. 1 is no set off 1.1 is 10 % too low etc.

