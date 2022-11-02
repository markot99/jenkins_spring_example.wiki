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
    ports:
      - 8080:8080
    restart: unless-stopped
  
volumes:
  jenkins_home:
```