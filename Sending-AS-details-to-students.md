This year (2025), I choose to manually send an email to each student with the AS details. Firstly, make a student list with names & emails in an Excel sheet. The copy the AS passwords from the /platform/groups/passwords.txt file into a separate sheet in excel then assign a AS number to each student. I then made the message in Excel that I wanted to send to each student using cell references for the name, AS number, Port number and SSH password. Then, I sent the message to each student via email. This worked well for me this year and it took roughly 30 minutes to send the emails after setting up the Excel sheet.

Previously in 2024, mailmeteor was used to send emails to students. I decided not to take this route as I found manually sending emails relatively easy and efficient. 


***


**Email Template:**

**Subject:**\
COMPX304 mini-internet access instructions and password

**Body:**\
Hi {{First name}},

For your COMPX304 networking labs and assignments, you will be managing
your own network.\
Your network number (AS number) is: {{AS}}

To access the mini-internet server (and your AS), use the following command:\
ssh root@mini.cms.waikato.ac.nz -p {{Port}}

Your SSH password is: {{SSH}}\
Please do not share this password with anyone else.\
I recommend setting up SSH-keys for easy access without having to input the password
each time, see the instructions in part D of the first lab.

You can access the server at home, or from the labs. If you are connecting remotely
then you will need to first connect to the Linux labs\
(ssh <username>@linux-labs.cms.waikato.ac.nz).


If you have any problems, please let me know at _YourEmail_

Good luck with your labs and assignments.


Cheers,\
_YourName_.