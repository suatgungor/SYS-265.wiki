In this lab, I setup docker on Ubuntu configured networking and deployed WordPress with docker-compose skills I learned while completing this lab is use docker-compose to deploy multi-container applications and sudo users on an Ubuntu system and also work with essential docker commands for manner containers.

to configure the network first check your IP address which is done with the command
-ip a
to configure a static IP I edited the netplan config file 
sudo nano /etc/netplan/00-installer-config.yaml

network:
  version: 2
  renderer: networkd
  ethernets:
    ens160:
      dhcp4: false
      addresses: [10.0.5.151/24]
      gateway4: 10.0.5.2
      nameservers:
        addresses: [10.0.5.5, 8.8.8.8]
this is what my configuration looked like
to save this use the command 
-sudo netplan apply
Addomg a sudo user 
-sudo adduser suat
-sudo usermod -aG sudo suat
-su - suat
-sudo whoami
Here are some important commands for docker
docker images | Show downloaded images
docker run -d -p 8080:80 nginx | Run a container in detached mode, exposing port 80
docker exec -it <container_id> sh | Open a shell inside a running container
docker logs <container_id> | View logs of a container
docker-compose up -d | Start services from a docker-compose.yml file
docker-compose down | Stop and remove all containers from a compose file

Final thoughts is making sure to format the YAMLY file correctly WITH NO TABS and that's about it everything else was a smooth ride
