# Maven instructions

Install Maven and JDK.
Last built using:
* Maven 3.2.5 and OpenJDK 1.8 on OS X (Yosemite 10.10.3)
* Maven 3.2.5 and OpenJDK 1.7 on Ubuntu 14.04

Run unit tests

    mvn test

Create an HPI file to install in Jenkins (HPI file will be in `target/slack.hpi`).

    mvn package
