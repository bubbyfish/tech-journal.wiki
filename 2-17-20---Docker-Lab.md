In this lab, I worked with Docker, a containerization service. I also worked with a new OS, Ubuntu 18.04. For this OS commands were a bit different so setting up the environment was a little different as well. For networking, I had to edit a file called 50-cloud-init.yaml. To do this I used the command _sudo vi /etc/netplan/50-cloud-init.yaml_. After I made my changes to the file, I saved and did the command _sudo netplan apply_. This simply applies the changes that I made in the file to the interface. Next, I had to update the hostname and then change the cloud.cfg file to save the hostname (stop it from being changed). I did this via _sudo hostnamectl set-hostname docker01-rose_ to change the hostname. Then I used _sudo vi /etc/cloud/cloud.cfg_ and changed the _preserve_hostname_ field to _true_. This disables the set+update hostname module, thus preventing the hostname from being edited. Next, I updated the /etc/hosts file to reflect my changes.  

Adding a sudo user was also a bit different. Here are the commands in order that I used:
1. sudo adduser rose
2. sudo usermod -aG sudo rose

As you can see, they are very similar to Centos 7. I even think that the Centos 7 syntax runs when entered into Ubuntu 18.04. I recall my classmates having trouble because they used the Centos 7 syntax instead of the Ubuntu syntax.

Some important docker commands from the lab that I find important to remember are:
* docker images - lists images downloaded on the box
* docker ps - lists running containers
* docker stop - stops running containers

