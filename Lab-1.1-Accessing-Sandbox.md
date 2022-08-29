This tech journal will describe how to access ec2 instance:   
* Launch sandbox through AWS canvas and click start lab   
* Once that loads you will click AWS on the top which will bring you to the instance console   
* Click Launch instance and select whichever instance you want, (DONT FORGET TO NAME IT) for this one I used Amazon Linux preset along with t2.micro instance type   
* Select vockey key pair type   
* Scroll to bottom and launch instance   
* Then go to your sandbox and click details which will then prompt you to download the ppk file   
* Then open putty under connection - set seconds between keepalive to 30, under session for the hostname paste the public ip of the instance, and then go to ssh -> auth and put in the key we downloaded earlier.   
* Then you should be able to connect to the instance.