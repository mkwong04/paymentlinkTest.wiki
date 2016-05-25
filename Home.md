## Steps for preparing as docker images


### i. create docker container using ubuntu image

***

* create a docker container name **paymentLink** with pseudo-TTY(-t) and STDIN opne(i) using **ubuntu** image and run bash shell (/bin/bash) command. This will enter the TTY
   
    `docker run --name paymentLink -ti ubuntu /bin/bash`

### ii. Prepare the container environment

***

* update the ubuntu package

   `apt-get update`

* Install git (as we need to check out from this repo)

    `apt-get install git`

* Install JRE 8 (can use `apt-cache search` to find by keyword)

    `apt-get install openjdk-8-jre-headless`

### iii. setting up play application for "paymentLink"

***

* create directory under e.g. /home/usr/paymentlink

* pull and clone a copy from this repo

    `git clone https://github.com/mkwong04/paymentlinkTest.git`

* change the mode for **start** file 
    
    `chmod 755 start`

* verify that the application can start properly

     `./start`

### iv. modify bash startup script handling for clean up paymentlink play app's RUNNING_PID

***

* install VI editor

    `apt-get install vim`

* edit the bash startup script

    `vi /etc/bash.bashrc`

* added the following line and save

