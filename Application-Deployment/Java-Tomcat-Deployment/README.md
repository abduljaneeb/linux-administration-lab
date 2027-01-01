# Java Web Application Deployment on Apache Tomcat

## Project Overview

This project demonstrates the installation and configuration of Java 17 and Apache Tomcat on a RHEL Linux server and the deployment of a simple Java web application using a WAR file.

## Objective

To understand the basic process of deploying a Java web application on Apache Tomcat in a Linux environment.

## Architecture

```text
       User / Web Browser
               |
               | HTTP Request
               | Port 8080
               v
         RHEL Linux Server
               |
               v
        Apache Tomcat Server
               |
               v
           Java 17
               |
               v
           myapp.war
               |
               v
            index.jsp
               |
               v
        Web Page Response
```

## Technologies Used

- RHEL Linux
- Java 17 (OpenJDK)
- Apache Tomcat 9
- JSP (JavaServer Pages)
- JAR utility
- Firewalld

## Practical Steps

1. Installed Java 17 and required utilities.
2. Installed Apache Tomcat.
3. Started and enabled the Tomcat service using systemd.
4. Verified Tomcat running on port 8080.
5. Created a simple JSP web application.
6. Packaged the application into a WAR file.
7. Deployed the WAR file into Tomcat's webapps directory.
8. Configured the firewall to allow TCP port 8080.
9. Verified the application through a web browser.

## Important Commands

### Install Java

```bash
dnf install java-17-openjdk-devel -y
```

### Install Tomcat

```bash
dnf install tomcat -y
```

### Manage Tomcat

```bash
systemctl start tomcat
systemctl enable tomcat
systemctl status tomcat
```

### Create WAR File

```bash
jar -cvf myapp.war -C myapp .
```

### Deploy Application

```bash
cp myapp.war /var/lib/tomcat/webapps/
```

### Configure Firewall

```bash
firewall-cmd --permanent --add-port=8080/tcp
firewall-cmd --reload
```

## Application Access

```text
http://SERVER-IP:8080/myapp/
```

## Documentation

Refer to the PDF documentation included in this repository for detailed installation steps, screenshots, and deployment verification.

## Learning Outcome

- Understood Java and Tomcat installation on Linux.
- Learned basic Tomcat service management using systemd.
- Understood JSP and WAR file packaging.
- Practised deploying a web application on Tomcat.
- Learned basic firewall configuration and application testing.

---

**Project Type:** Beginner-Level Hands-on Practical

**Environment:** RHEL Linux

**Author:** Abdul Janeeb
