# Jenkins CI/CD Pipeline

## Project Overview
This project demonstrates Continuous Integration and Continuous Deployment using Jenkins.

## Technologies Used
- Jenkins
- Git and GitHub
- Java 21
- Maven
- JUnit

## Pipeline Stages
1. Checkout source code
2. Build application
3. Run JUnit tests
4. Deploy application to staging

## Deployment Location
/var/lib/jenkins/staging

## Automation
Jenkins uses Poll SCM to check GitHub for new changes every 5 minutes.
