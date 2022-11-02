```
version: '3.8'
services:
  socat:
    image: alpine/socat
    command: tcp-listen:2375,fork,reuseaddr unix-connect:/var/run/docker.sock
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    restart: unless-stopped
  jenkins:
    image: jenkins/jenkins:lts
    user: root
    container_name: jenkinsbuild
    environment:
      - TZ=Europe/Berlin
    volumes:
      - jenkins_home:/var/jenkins_home
    ports:
      - 8080:8080
    restart: unless-stopped
  
volumes:
  jenkins_home:
```