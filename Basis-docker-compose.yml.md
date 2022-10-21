```version: '3.8'
services:
  jenkins:
    image: jenkins/jenkins:lts
    user: root
    container_name: jenkinsbuild
    environment:
      - TZ=Europe/Berlin
    volumes:
      - jenkins_home:/var/jenkins_home
    restart: unless-stopped
  
volumes:
  jenkins_home:
```