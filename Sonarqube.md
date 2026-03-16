Run the EC2 Server for Sonarqube
sudo apt update
Now install docker using docker documentation.
sudo chmod 666 /var/run/docker.sock   (So that all other users have access to execute commands)
docker run -d --name sonar -p 9000:9000 sonarqube:lts-community
localIP:9000 (Sonarqube will be running)
