<br><br>

<a href="https://ibb.co/giCwU5"><img src="https://preview.ibb.co/j4pzhQ/smellsgood_logo.png" alt="smellsgood_logo" border="1"></a>
<br>

# **1. Installation - Getting Started**
This directory contains the client side of the application. 
In order to run it, you can clone the repository from Spring Tool Suite (STS). 
If you have any errors, Update the Project (Maven -> Update Project).

Be sure that you have an active internet connection, because the needed libraries must be downloaded by the pom.xml file and the application use web services in order to perform the sonar analysis.

You can run the application from STS, (RUN as spring boot Application), or using Docker.

If you want to user docker, you should follow the following steps:
1. cd in the project folder
2. mvn install
3. docker build -t softwarefactoryws .
4. docker run -p 8080:8080 -d --name softwarefactoryws softwarefactoryws

The Application should be now be reachable at localhost:8080.
If you want to change the port, run the commang run with port:8080

# **2. Landing Page**


