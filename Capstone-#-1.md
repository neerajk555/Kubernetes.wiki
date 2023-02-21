### Deploying Dockerised React Application on AWS ECS using the Terraform

In this project, we would be working on a pre-developed React Weather Application, which can be easily cloned from [GitHub Repo](https://github.com/neerajk555/to-do-things) and moving the web application in the containers using the AWS Elastic Container Service(ECS) using the Terraform as an Infrastructure as Code tool.

> Quick Note: For anonymous users, the rate limit is set to 100 pulls per 6 hours per IP address. For authenticated users, it's 200 pulls per 6 hour period. Users with a paid Docker subscription get up to 5000 pulls per day. If you require a higher number of pulls, you can also purchase an Enhanced Service Account add-on. [Download rate limit](https://docs.docker.com/docker-hub/download-rate-limit/#:~:text=For%20anonymous%20users%2C%20the%20rate,Enhanced%20Service%20Account%20add%2Don.) 
> Feel free to use the ECR Market Place if the limit exhaust - public.ecr.aws/docker/library/node:16.18.1-alpine 

We will be working on how to move the Weather web-app on the AWS ECS container service by building a Docker Image and moving in the AWS Elastic Container Registry service.

Make sure to provide unique name to every resource - feel free to edit the configuration files if needed

### Overview and Steps To be Followed

* Create and launch an EC2 Instance with Amazon Linux 2 by adding SSH, HTTP and HTTPS to the security group. Don't forget to create and download the EC2 key pair that helps to connect via the SSH
* SSH to the EC2 instance
* On your EC2 instance, install git by running the following commands:
```
sudo yum update -y
sudo yum install git -y
git version
```
* Next, install nodejs on your EC2 instance by running the following command:
```
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.3/install.sh | bash
. ~/.nvm/nvm.sh
nvm install 16
```
* Test that Node.js is installed and running correctly by typing the following at the command line. 
`node -e "console.log('Running Node.js ' + process.version)"`

* Next, install docker on your EC2 instance by running the following command:
```
sudo yum update -y
sudo amazon-linux-extras install docker
sudo service docker start
sudo usermod -a -G docker ec2-user
```
* Reboot your instance using the console.
* Once your instance is up and running - SSH into the machine and run - `sudo service docker start`
* Verify that the ec2-user can run Docker commands without sudo - `docker info `
* _In some cases, you may need to reboot your instance to provide permissions for the ec2-user to access the Docker daemon. Try rebooting your instance if you see the following error "Cannot connect to the Docker daemon. Is the docker daemon running on this host?" _

* Next, install Terrform on your EC2 instance by running the following command:
```
sudo yum install -y yum-utils
sudo yum-config-manager --add-repo https://rpm.releases.hashicorp.com/AmazonLinux/hashicorp.repo
sudo yum -y install terraform
```
* Verify the installation, run `terraform -help`
* Verify that the installation worked by opening a new terminal session and listing Terraform's available subcommands.


We would be following the steps as mentioned below in order so that we would be able to replicate the same scenario on your local instance with the complete application deployed on AWS instance:

* Git Clone the Weather Application Repository.
* Dockerise the React based web application.
* Create an image repository on AWS ECR and push the image.
* Create an AWS ECS cluster.
* Create an AWS ECS task.
* Create an AWS ECS service.
* Create an elastic load balancer for traffic balancing.

**Step 1. Cloning the Weather Web Application on the EC2 machine**

* First, run the following command to clone the React weather application and navigate to the project’s directory: 
  `git clone https://github.com/neerajk555/to-do-things`
* Next, create an npm project: `cd weather-app-indicator`
* Install all the pre-requisite Node packages: `npm install`
* Run the React web application `npm start`
* You should see your app at `http://localhost:3000/:`
* Our app can be accessed using the public IP. But we will look into that later. Do a Ctrl+c to exit. 
* _If you are interested to see the mock React App and it's output - perform all the above mentioned steps(Cloning the Weather Web Application) on your training VM._

**Step 2. Dockerize the React App**

* Create a Dockerfile in your project directory and populate it with the following code: 

> **Note - you can make changes to adjust to latest versions and if the pull rate limit is exhausted then try replacing the base image** 
> `FROM node:13.12.0-alpine` to `FROM public.ecr.aws/docker/library/node:16.18.1-alpine`

```
# pull official base image
FROM node:13.12.0-alpine

# set working directory
WORKDIR /app

# add `/app/node_modules/.bin` to $PATH
ENV PATH /app/node_modules/.bin:$PATH

# install app dependencies
COPY package.json ./
COPY package-lock.json ./
RUN npm install --silent
RUN npm install react-scripts@3.4.1 -g --silent

# add app
COPY . ./

# Make port 3000 available to the world outside this container
EXPOSE 3000

# start app
CMD ["npm", "start"]
```

**Step 3. Push the React App to AWS ECR**

* Now it is time we push our container to a container registry service — in this case, we will use AWS ECR.
* Instead of using the AWS UI, we will use terraform to create our repository.
* In your directory create a file called main.tf. Populate your file with the following commented code by adding your access and secret keys 
```
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 4.0"
    }
  }
}

# Configure the AWS Provider
provider "aws" {
    region="us-west-2"
    access_key = "replace your key"
    secret_key = "replace your key"
}

resource "aws_ecr_repository" "my_first_ecr_repo" {
  name = "my-first-ecr-repo" # Naming my repository
}
```

* Next, in your terminal, type:
> `terraform init` 

> `terraform apply` 

* You will then be shown an execution plan with the changes terraform will make on AWS. Type **yes**
* _We will be using the `terraform apply` command repeatedly throughout this tutorial to deploy our changes. _
* If you then navigate to the AWS ECR service on your AWS Console, you should see your newly created repository.
* Now we can push our React application image up to this repository. Click on the repository and click View push commands. 

![image](https://user-images.githubusercontent.com/35992840/219017416-200455ce-99cf-4c5c-b043-d2825bc3fbdf.png)

* A modal will appear with four commands you need to run locally in order to have your image pushed up to your repository. 

![image](https://user-images.githubusercontent.com/35992840/219017546-ee1ce1ce-76a1-4bf7-b624-84f06f96ee3c.png)

* Once you have run the above commands, you should be able to view your pushed image in your repository.

**Step 4. Create the AWS ECS Cluster**

* Now, let’s move over to creating the AWS Elastic Container Service(ECS) and click Clusters to create a new cluster for usage. You should see the empty page on the console.
* Next, add this code to your terraform file and redeploy your infrastructure with `terraform apply`
```
resource "aws_ecs_cluster" "my_cluster" {
  name = "my-cluster" # Naming the cluster
}
```
* You should then see your new cluster on your console.


**Step 5. Create the First Task**

* Now, let’s jump over to creating our first terraform task definition for ECS cluster which was created previously.
* Developing a task and writing out it is a bit more involved and complex than creating a cluster.
* Add the following code to your terraform script:
```
resource "aws_ecs_task_definition" "my_first_task" {
  family                   = "my-first-task" # Naming our first task
  container_definitions    = <<DEFINITION
  [
    {
      "name": "my-first-task",
      "image": "${aws_ecr_repository.my_first_ecr_repo.repository_url}",
      "essential": true,
      "portMappings": [
        {
          "containerPort": 3000,
          "hostPort": 3000
        }
      ],
      "memory": 512,
      "cpu": 256
    }
  ]
  DEFINITION
  requires_compatibilities = ["FARGATE"] # Stating that we are using ECS Fargate
  network_mode             = "awsvpc"    # Using awsvpc as our network mode as this is required for Fargate
  memory                   = 512         # Specifying the memory our container requires
  cpu                      = 256         # Specifying the CPU our container requires
  execution_role_arn       = "${aws_iam_role.ecsTaskExecutionRole.arn}"
}

resource "aws_iam_role" "ecsTaskExecutionRole" {
  name               = "ecsTaskExecutionRole"
  assume_role_policy = "${data.aws_iam_policy_document.assume_role_policy.json}"
}

data "aws_iam_policy_document" "assume_role_policy" {
  statement {
    actions = ["sts:AssumeRole"]

    principals {
      type        = "Service"
      identifiers = ["ecs-tasks.amazonaws.com"]
    }
  }
}

resource "aws_iam_role_policy_attachment" "ecsTaskExecutionRole_policy" {
  role       = "${aws_iam_role.ecsTaskExecutionRole.name}"
  policy_arn = "arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy"
}

```
* _Challenge Tip: Make changes to the terraform file - by yourself if you see any resource missing or any configuration missing. If you see all is ok, then proceed _
* Did you noticed, how we specify the image by referencing the repository URL of our other terraform resource.
* Even we have provided the port mapping of 3000. We also need to create an IAM role so that tasks have the correct permissions to execute. 
* If you click Task Definitions in AWS ECS, you should see your new task.

**Step 6. Create the AWS ECS Service**

* Wonderful, till now we have created a cluster and a task definition.

* It is time that we spin up a few containers in our cluster through the creation of a service that will use our newly created task definition as a blueprint. If we examine the [documentation in Terraform for an ECS service](https://www.terraform.io/docs/providers/aws/r/ecs_service.html), we find that we need the following terraform code as a minimum

```
resource "aws_ecs_service" "my_first_service" {
  name            = "my-first-service"                             # Naming our first service
  cluster         = "${aws_ecs_cluster.my_cluster.id}"             # Referencing our created Cluster
  task_definition = "${aws_ecs_task_definition.my_first_task.arn}" # Referencing the task our service will spin up
  launch_type     = "FARGATE"
  desired_count   = 3 # Setting the number of containers we want deployed to 3
}
```

* However, if you try to deploy this, you will get the following error:
* `Network Configuration must be provided when networkMode 'awsvpc' is specified`
* As we are using Fargate, our tasks need to specify that the network mode is awsvpc.
* As a result, we need to extend our service to include a network configuration. 
* You may have not known it yet, but our cluster was automatically deployed into your account’s default VPC.
* However, for a service, this needs to be explicitly stated, even if we wish to continue using the default VPC and subnets. 
* First, we need to create reference resources to the default VPC and subnets so that they can be referenced by our other resources.
```

# Providing a reference to our default VPC
resource "aws_default_vpc" "default_vpc" {
}

# Providing a reference to our default subnets
resource "aws_default_subnet" "default_subnet_a" {
  availability_zone = "us-west-2a"
}

resource "aws_default_subnet" "default_subnet_b" {
  availability_zone = "us-west-2b"
}

resource "aws_default_subnet" "default_subnet_c" {
  availability_zone = "us-west-2c"
}
```
* Next, we need to adjust our AWS ECS service created above to reference the default subnets:

```
resource "aws_ecs_service" "my_first_service" {
  name            = "my-first-service"                             # Naming our first service
  cluster         = "${aws_ecs_cluster.my_cluster.id}"             # Referencing our created Cluster
  task_definition = "${aws_ecs_task_definition.my_first_task.arn}" # Referencing the task our service will spin up
  launch_type     = "FARGATE"
  desired_count   = 3 # Setting the number of containers we want deployed to 3

  network_configuration {
    subnets          = ["${aws_default_subnet.default_subnet_a.id}", "${aws_default_subnet.default_subnet_b.id}", "${aws_default_subnet.default_subnet_c.id}"]
    assign_public_ip = true # Providing our containers with public IPs
  }
}
```
* Once deployed, click on your cluster, and you should then see your service created above being modified with the changes being applied in the above main.tf script file.
* If you click on your service and the Tasks tab, you should also see that three tasks/containers have been spun up.


**Step 7. Creating an Elastic Load Balancer(ELB)**

* Now to access each containerised web application we have 3 different unique container urls point to each web app hosted in the container.
* At last the end task in this process is to create a load balancer through which we can access our containers.
* The logic behind having the load balanced is that it provides a single URL which will behind the scenes, will redirect our traffic to our underlying containers. Add the following commented terraform code:
```
resource "aws_alb" "application_load_balancer" {
  name               = "test-lb-tf" # Naming our load balancer
  load_balancer_type = "application"
  subnets = [ # Referencing the default subnets
    "${aws_default_subnet.default_subnet_a.id}",
    "${aws_default_subnet.default_subnet_b.id}",
    "${aws_default_subnet.default_subnet_c.id}"
  ]
  # Referencing the security group
  security_groups = ["${aws_security_group.load_balancer_security_group.id}"]
}

# Creating a security group for the load balancer:
resource "aws_security_group" "load_balancer_security_group" {
  ingress {
    from_port   = 80 # Allowing traffic in from port 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"] # Allowing traffic in from all sources
  }

  egress {
    from_port   = 0 # Allowing any incoming port
    to_port     = 0 # Allowing any outgoing port
    protocol    = "-1" # Allowing any outgoing protocol 
    cidr_blocks = ["0.0.0.0/0"] # Allowing traffic out to all IP addresses
  }
}
```

* Note how we also create a security group for the load balancer. This security group is used to control the traffic allowed to and from the load balancer. If you deploy your code, navigate to EC2, and click Load balancers.
* Note that if you click on the URL, you will see an error, as you have not specified where the traffic should be directed.
* To direct traffic we need to create a target group and listener. Each target group is used to route requests to one or more registered targets (in our case, containers).
* When you create each listener rule, you specify a target group and conditions. Traffic is then forwarded to the corresponding target group. Modifying the main.tf file for the AWS ELB target group as follows:

```


resource "aws_lb_target_group" "target_group" {
  name        = "target-group"
  port        = 80
  protocol    = "HTTP"
  target_type = "ip"
  vpc_id      = "${aws_default_vpc.default_vpc.id}" # Referencing the default VPC
  health_check {
    matcher = "200,301,302"
    path = "/"
  }
}

resource "aws_lb_listener" "listener" {
  load_balancer_arn = "${aws_alb.application_load_balancer.arn}" # Referencing our load balancer
  port              = "80"
  protocol          = "HTTP"
  default_action {
    type             = "forward"
    target_group_arn = "${aws_lb_target_group.target_group.arn}" # Referencing our tagrte group
  }
}
```
* If you view the Listeners tab of your load balancer, you should see a listener that forwards traffic to your target group
* If you click on your target group and then click the Targets tag, you will see a message saying, “There are no targets registered to this target group”
* This is because we have not linked our ECS service to our load balancer. We can change this by altering our service code to reference the targets
```
resource "aws_ecs_service" "my_first_service" {
  name            = "my-first-service"                             # Naming our first service
  cluster         = "${aws_ecs_cluster.my_cluster.id}"             # Referencing our created Cluster
  task_definition = "${aws_ecs_task_definition.my_first_task.arn}" # Referencing the task our service will spin up
  launch_type     = "FARGATE"
  desired_count   = 3 # Setting the number of containers to 3

  load_balancer {
    target_group_arn = "${aws_lb_target_group.target_group.arn}" # Referencing our target group
    container_name   = "${aws_ecs_task_definition.my_first_task.family}"
    container_port   = 3000 # Specifying the container port
  }

  network_configuration {
    subnets          = ["${aws_default_subnet.default_subnet_a.id}", "${aws_default_subnet.default_subnet_b.id}", "${aws_default_subnet.default_subnet_c.id}"]
    assign_public_ip = true # Providing our containers with public IPs
  }
}
```

* Now, if you refresh the Targets tab, you should see your three containers which were created above using the terraform in the AWS ECS service.
* Note how the status of each container is unhealthy. This is because the ECS service does not allow traffic in by default. We can change this by creating a security group for the ECS service that allows traffic only from the application load balancer security group:
```
resource "aws_ecs_service" "my_first_service" {
  name            = "my-first-service"                             # Naming our first service
  cluster         = "${aws_ecs_cluster.my_cluster.id}"             # Referencing our created Cluster
  task_definition = "${aws_ecs_task_definition.my_first_task.arn}" # Referencing the task our service will spin up
  launch_type     = "FARGATE"
  desired_count   = 3 # Setting the number of containers to 3

  load_balancer {
    target_group_arn = "${aws_lb_target_group.target_group.arn}" # Referencing our target group
    container_name   = "${aws_ecs_task_definition.my_first_task.family}"
    container_port   = 3000 # Specifying the container port
  }

  network_configuration {
    subnets          = ["${aws_default_subnet.default_subnet_a.id}", "${aws_default_subnet.default_subnet_b.id}", "${aws_default_subnet.default_subnet_c.id}"]
    assign_public_ip = true                                                # Providing our containers with public IPs
    security_groups  = ["${aws_security_group.service_security_group.id}"] # Setting the security group
  }
}


resource "aws_security_group" "service_security_group" {
  ingress {
    from_port = 0
    to_port   = 0
    protocol  = "-1"
    # Only allowing traffic in from the load balancer security group
    security_groups = ["${aws_security_group.load_balancer_security_group.id}"]
  }

  egress {
    from_port   = 0 # Allowing any incoming port
    to_port     = 0 # Allowing any outgoing port
    protocol    = "-1" # Allowing any outgoing protocol 
    cidr_blocks = ["0.0.0.0/0"] # Allowing traffic out to all IP addresses
  }
}
```
* If you again check your target containers, they should now be healthy status
* You should also be able to access your containers through your load balancer URL

* We have successfully migrated our local React Web Weather application on the AWS ECS Services using the Terraform as Infrastructure as Code tool. 

**BONUS Milestone:** _If you have successfully executed this project using Docker and Terraform scripts - try deploying this application using AWS Console -UI. Understand the challenges. Makes notes for the final presentation Deck - on the pro's and con's of the 2 different process! **_

### The complete main.tf file for the end-to-end terraform infrastructure creation script 

```
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 4.0"
    }
  }
}

# Configure the AWS Provider
provider "aws" {
    region="us-west-2"
    access_key = "Replace your access key"
    secret_key = "Replace your secret key"
}

# Providing a reference to our default VPC
resource "aws_default_vpc" "default_vpc" {
}

# Providing a reference to our default subnets
resource "aws_default_subnet" "default_subnet_a" {
  availability_zone = "us-west-2a"
}

resource "aws_default_subnet" "default_subnet_b" {
  availability_zone = "us-west-2b"
}

resource "aws_default_subnet" "default_subnet_c" {
  availability_zone = "us-west-2c"
}

resource "aws_ecr_repository" "my_first_ecr_repo" {
  name = "my-first-ecr-repo"
}

resource "aws_ecs_cluster" "my_cluster" {
  name = "my-cluster" # Naming the cluster
}


resource "aws_ecs_task_definition" "my_first_task" {
  family                   = "my-first-task" # Naming our first task
  container_definitions    = <<DEFINITION
  [
    {
      "name": "my-first-task",
      "image": "${aws_ecr_repository.my_first_ecr_repo.repository_url}",
      "essential": true,
      "portMappings": [
        {
          "containerPort": 3000,
          "hostPort": 3000
        }
      ],
      "memory": 512,
      "cpu": 256
    }
  ]
  DEFINITION
  requires_compatibilities = ["FARGATE"] # Stating that we are using ECS Fargate
  network_mode             = "awsvpc"    # Using awsvpc as our network mode as this is required for Fargate
  memory                   = 512         # Specifying the memory our container requires
  cpu                      = 256         # Specifying the CPU our container requires
  execution_role_arn       = "${aws_iam_role.ecsTaskExecutionRole.arn}"
}

resource "aws_iam_role" "ecsTaskExecutionRole" {
  name               = "ecsTaskExecutionRole"
  assume_role_policy = "${data.aws_iam_policy_document.assume_role_policy.json}"
}

data "aws_iam_policy_document" "assume_role_policy" {
  statement {
    actions = ["sts:AssumeRole"]

    principals {
      type        = "Service"
      identifiers = ["ecs-tasks.amazonaws.com"]
    }
  }
}

resource "aws_iam_role_policy_attachment" "ecsTaskExecutionRole_policy" {
  role       = "${aws_iam_role.ecsTaskExecutionRole.name}"
  policy_arn = "arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy"
}

resource "aws_alb" "application_load_balancer" {
  name               = "test-lb-tf" # Naming our load balancer
  load_balancer_type = "application"
  subnets = [ # Referencing the default subnets
    "${aws_default_subnet.default_subnet_a.id}",
    "${aws_default_subnet.default_subnet_b.id}",
    "${aws_default_subnet.default_subnet_c.id}"
  ]
  # Referencing the security group
  security_groups = ["${aws_security_group.load_balancer_security_group.id}"]
}

# Creating a security group for the load balancer:
resource "aws_security_group" "load_balancer_security_group" {
  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"] # Allowing traffic in from all sources
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

resource "aws_lb_target_group" "target_group" {
  name        = "target-group"
  port        = 80
  protocol    = "HTTP"
  target_type = "ip"
  vpc_id      = "${aws_default_vpc.default_vpc.id}" # Referencing the default VPC
}

resource "aws_lb_listener" "listener" {
  load_balancer_arn = "${aws_alb.application_load_balancer.arn}" # Referencing our load balancer
  port              = "80"
  protocol          = "HTTP"
  default_action {
    type             = "forward"
    target_group_arn = "${aws_lb_target_group.target_group.arn}" # Referencing our target group
  }
}

resource "aws_ecs_service" "my_first_service" {
  name            = "my-first-service"                             # Naming our first service
  cluster         = "${aws_ecs_cluster.my_cluster.id}"             # Referencing our created Cluster
  task_definition = "${aws_ecs_task_definition.my_first_task.arn}" # Referencing the task our service will spin up
  launch_type     = "FARGATE"
  desired_count   = 3 # Setting the number of containers to 3

  load_balancer {
    target_group_arn = "${aws_lb_target_group.target_group.arn}" # Referencing our target group
    container_name   = "${aws_ecs_task_definition.my_first_task.family}"
    container_port   = 3000 # Specifying the container port
  }

  network_configuration {
    subnets          = ["${aws_default_subnet.default_subnet_a.id}", "${aws_default_subnet.default_subnet_b.id}", "${aws_default_subnet.default_subnet_c.id}"]
    assign_public_ip = true                                                # Providing our containers with public IPs
    security_groups  = ["${aws_security_group.service_security_group.id}"] # Setting the security group
  }
}


resource "aws_security_group" "service_security_group" {
  ingress {
    from_port = 0
    to_port   = 0
    protocol  = "-1"
    # Only allowing traffic in from the load balancer security group
    security_groups = ["${aws_security_group.load_balancer_security_group.id}"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```




