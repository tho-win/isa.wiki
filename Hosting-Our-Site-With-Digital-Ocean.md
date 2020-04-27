# About Digital Ocean 

Digital Ocean is a cloud hosting company that is headquartered in New York City. On Wikapedia pages they boast that they are made for scalable products that are hosting in many locations and for many people. 

![Digital Ocean Homepage](https://github.com/eriktoor/images/blob/master/isa/digitalOceanSite.JPG)

# Getting Setup With Digital Ocean 

After emailing Professor Pinckney to request an invite we got the invitation, went to the invite page, and set up the account. 

![Invite Link Took Us Here](https://github.com/eriktoor/images/blob/master/isa/digitalOceanAccet.JPG)

Then the steps to getting our site hosted included: 

1. Create a Digitalocean droplet. It is important that we create an SSH key in our local machine and include it as SSH key for the droplet while creating so accessing it with SSH from local machine is easier.
2. After the droplet is created and running, SSH into the VM to:
 - set up the ~cs4501/db folder and MySQL databases
 - install docker and docker-compose
3. Using SCP, transfer the source code into ~cs4501/app on the VM
4. Added IP of the VM to allowed host in setting.py in web, exp and models.
5. For security reasons, set Debug=False in settings.py of all applications. In docker-compose.yml, remove the ports of web, exp and models containers and add expose: "8000" so that they can only be accessed by traffics from within the apps but not outside. 
6. In the VM, deploy the application with docker-compose similar to deploying locally.