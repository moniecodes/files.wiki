This project contains a Play! Scala API service that is deployed to [ECS](https://aws.amazon.com/ecs/) via CircleCI using Docker containers. This service also includes automated documentation and web views via Swagger.

# Requirements

Basic [play! framework](https://www.playframework.com/documentation) requirements, plus:
* [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-install.html) 
* [Docker](https://www.docker.com)
* [Terraform](terraform.io)
* [CircleCI](https://circleci.com)

## Environment Variables

      AWS_ACCOUNT_ID .       = ''
      AWS_ACCESS_KEY_ID      = ''
      AWS_SECRET_ACCESS_KEY  = ''
      AWS_RESOURCE_PREFIX    = "catalog-svc"

      # Play! specific, production key (sbt playGenerateSecret)
      APPLICATION_SECRET     = ''

## AWS Setup
* Install AWS CLI 

      pip3 install awscli --upgrade --user
* Configure AWS, run the following and follow the steps 

      aws configure 
* APPLICATION_ID, APPLICATION_SECRET are generated when an access key is created. Take care of these, and never commit or post.

# Creating a Dockerfile
This Docker image must load all environment dependencies, compile the project and specify a launch command for services. 

- Install [Docker](https://docs.docker.com/v17.12/install/)  
- All docker files must start with `FROM`, importing Base image. 
- The unzip commands are Play! specific, copying project plugins definitions to root location  
      
      FROM openjdk:11.0.3-jre

      # ~~~ Environment vars and build args
      ENV PORT            80

      ENV SCALA_VERSION 2.12.8
      ENV SBT_VERSION 1.2.8

      ENV APPLICATION_SECRET ''
      # ~~~

      # ~~~ Cache play service build
      COPY . /tmp/
      WORKDIR /tmp
      # ~~~

      # ~~~ Unzip play distributable
      RUN set -x && unzip -o -d app target/universal/*-1.0-SNAPSHOT.zip && mv app/*/* app/ && rm app/bin/*.bat && 
      mv app/bin/* app/bin/start

- The next `RUN` commands will install dependencies to run this application, in this case, sbt/scala. 
- The `TODO` suggests we can simplify if there is a play! plugin prepackaged, or a base image here.

      # ~~~ Install sbt and scala
      RUN \
      curl -fsL https://downloads.typesafe.com/scala/$SCALA_VERSION/scala-$SCALA_VERSION.tgz | tar xfz - -C /root/ && \
      echo >> /root/.bashrc && \
      echo "export PATH=~/scala-$SCALA_VERSION/bin:$PATH" >> /root/.bashrc

      # ~~~ TODO: Pull in play plugins for a cleaner compile via 'sbt dist'
      RUN \
      curl -L -o sbt-$SBT_VERSION.deb https://dl.bintray.com/sbt/debian/sbt-$SBT_VERSION.deb && \
      dpkg -i sbt-$SBT_VERSION.deb && \
      rm sbt-$SBT_VERSION.deb && \
      apt-get update && \
      apt-get install sbt && \
      sbt sbtVersion
      # ~~~

- Most critical part is specifying the proper command to run the application

      # ~~~ Expose the port from this container
      EXPOSE ${PORT}
      # ~~~

      # ~~ Run this command to launch service
      WORKDIR /tmp/app
      CMD bin/start -Dhttps.port=${PORT} -Dplay.http.secret.key=d${APPLICATION_SECRET}
      # ~~~

* Reference [Dockerfile](https://github.com/cxnfashion/catalog-svc/blob/master/Dockerfile)

## Building, running and deploying Docker images to ECR

* **Create** an example ECR repository to hold (for the purposes of the next couple of steps)
      
      aws ecr create-repository --repository-name test-service-scala
* **Build** local Docker image an example ECR repository to hold 
   
      docker build -t catalog-svc .

* **Tag** the local Docker image 

      docker tag catalog-svc:latest ${REPOSITORY_URL}/test-service-scala:latest

* **Push** this Docker image to ECR
      
      $(aws ecr get-login --no-include-email --region us-east-2)
      docker push ${REPOSITORY_URL}/test-service-scala:latest

* **Run** the docker file

      docker run -p 80:9000 ${REPOSITORY_URL}/test-service-scala:latest

* Reference [Build script](https://github.com/cxnfashion/catalog-svc/blob/master/build.sh)

# CircleCI 

* Project configuration
     
      Environment Variables

      APPLICATION_SECRET	xxxx616f	
      AWS_ACCESS_KEY_ID	        xxxxIQZQ	
      AWS_ACCOUNT_ID	        xxxx6476	
      AWS_DEFAULT_REGION	xxxxst-2	
      AWS_ECR_ACCOUNT_URL	xxxx.com	
      AWS_RESOURCE_NAME_PREFIX	xxxx-svc	 
      AWS_SECRET_ACCESS_KEY	xxxxORGh
   
* Using [Orbs](https://circleci.com/orbs/registry/) - Simplify configs by leveraging circleci built in and community orbs, with discretion

      version: 2.1
      machine:
      timezone: UTC
      java:
          version: oraclejdk11
      orbs:
         aws-ecr: circleci/aws-ecr@4.0.1
         aws-ecs: circleci/aws-ecs@0.0.8

## Workflow  

      1. Build play! distributable
      2. Build and push docker image
      3. Update AWS Service

* **Build distributable** It is important we persist this /target output to workspace for docker build and next step

         steps:
            - run:
              name: Get sbt binary
              command: |
                      apt update && apt install -y curl
                      curl -L -o sbt-$SBT_VERSION.deb https://dl.bintray.com/sbt/debian/sbt-$SBT_VERSION.deb
                      dpkg -i sbt-$SBT_VERSION.deb
                      rm sbt-$SBT_VERSION.deb
                      apt-get update
                      apt-get install -y sbt python-pip git
                      pip install awscli
                      apt-get clean && apt-get autoclean
           - checkout
           - run:
             name: Build project
             command: sbt dist
           - persist_to_workspace:
             root: ~/project
             paths:
               - target
               - project
               - Dockerfile
               - build.sbt

* **Build and push docker image** Attaching to workspace is key to pick up our output from previous step, we do not want a fresh checkout 

      - aws-ecr/build_and_push_image:
          requires:
            - build_dist
          account-url: AWS_ECR_ACCOUNT_URL
          aws-access-key-id: AWS_ACCESS_KEY_ID
          aws-secret-access-key: AWS_SECRET_ACCESS_KEY
          repo: "${AWS_RESOURCE_NAME_PREFIX}"
          region: AWS_DEFAULT_REGION
          tag: "${CIRCLE_SHA1}"
          attach-workspace: true
          workspace-root: ~/project
          checkout: false

* **Update ECS service**

      - aws-ecs/deploy-service-update:
          requires:
            - aws-ecr/build_and_push_image
          aws-region: ${AWS_DEFAULT_REGION}
          family: "${AWS_RESOURCE_NAME_PREFIX}-service"
          cluster-name: "${AWS_RESOURCE_NAME_PREFIX}-cluster"
          container-image-name-updates: "container=${AWS_RESOURCE_NAME_PREFIX}-service,image-and-tag=${AWS_ECR_ACCOUNT_URL}/${AWS_RESOURCE_NAME_PREFIX}:${CIRCLE_SHA1}"
          verify-revision-is-deployed: true

* Reference [CircleCI config](https://github.com/cxnfashion/catalog-svc/blob/master/.circleci/config.yml)

# AWS Stack & CloudFormations

## CloudFormations
* In this example Cloudformation stacks consist of two Clusters, one that is running EC2 capabilities, and one that is running on FARGATE capabilities

* FARGATE clusters are reserved for Production and Staging environments whereas EC2 clusters are used for integration and sandbox environments where instance access can serve useful.

* [Templates](https://github.com/cxnfashion/catalog-svc/tree/master/terraform_deploy/cloudformation-templates)

## Terraform

* [Install Terraform](https://www.terraform.io/downloads.html) and add to PATH
* variables.tf

      variable "aws_access_key" {}
      variable "aws_secret_key" {}
      variable "aws_account_id" {}
      variable "aws_region" {
        description = "AWS region e.g. us-east-1 (Please specify a region supported by the Fargate launch type)"
      }
      variable "aws_resource_prefix" {
        description = "Prefix to be used in the naming of some of the created AWS resources e.g. demo-webapp"
      }
      variable "application_secret" {
        description = "Secret key to set as environment variable"
      }
      variable "create_ec2" {
       description = "Also create an EC2 cluster"
      }

* Creating ECR (image repo)

      resource "aws_ecr_repository" "service-repository" {
        name = "${local.aws_ecr_repository_name}"
      }

* Creating public VPC

      resource "aws_cloudformation_stack" "vpc" {
        name = "${local.aws_vpc_stack_name}"
        template_body = "${file("cloudformation-templates/fargate/public-vpc.yml")}"
        capabilities = ["CAPABILITY_NAMED_IAM"]

        parameters {
         ClusterName = "${local.aws_ecs_cluster_name}"
         ExecutionRoleName = "${local.aws_ecs_execution_role_name}"
        }
      }

* Creating public service in ECS cluster

      resource "aws_cloudformation_stack" "ecs_service" {
        name = "${local.aws_ecs_service_stack_name}"
        template_body = "${file("cloudformation-templates/fargate/public-service.yml")}"
        depends_on = ["aws_cloudformation_stack.vpc"]

        parameters {
          ContainerMemory = 1024
          ContainerPort = 9000
          StackName = "${local.aws_vpc_stack_name}"
          ServiceName = "${local.aws_ecs_service_name}"
          ApplicationSecret = "${var.application_secret}"
         # Note: Since ImageUrl parameter is not specified, the Service
         # will be deployed with the nginx image when created
       }
      }

* To build stack

      terraform init
      terraform plan
      terraform apply

# Troubleshooting
* ECS updates and terraform execution

    https://aws.amazon.com/premiumsupport/knowledge-center/cloudformation-custom-name/

# Open Questions
* Local docker environments and development, what is standard practice?
* Image tagging practices - should we tag $CIRCLESHA1 & :latest?

# Further Reading
* [Play! with Docker - Medium](https://medium.com/@shatil/play-framework-https-hello-world-with-docker-62963cf26daf)
* [Play! Akka on ECS](https://medium.com/@ukayani/deploying-clustered-akka-applications-on-amazon-ecs-fbcca762a44c)
* [CircleCI - ECS Orb](https://circleci.com/orbs/registry/orb/circleci/aws-ecs)
* [CircleCI - Workspaces and Sharing Data](https://circleci.com/docs/2.0/workflows/#using-workspaces-to-share-data-among-jobs)
* [Scala / Play! image](https://hub.docker.com/r/ysihaoy/scala-play/dockerfile)
* [CloudFormation Best Practices](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/best-practices.html#donttouch)

