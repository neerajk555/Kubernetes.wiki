**Standardize your deployment workflow**

![](https://content.hashicorp.com/api/assets?product=tutorials&version=main&asset=public%2Fimg%2Fterraform%2Fterraform-iac.png)

### How Terraform Works?

![image](https://user-images.githubusercontent.com/35992840/217855442-7d2b7161-0f60-4ba1-84bf-6c69e7b6c832.png)

### Terraform LifeCycle

![image](https://user-images.githubusercontent.com/35992840/217855281-05d014ef-f913-4b6e-acbd-8370b4f39500.png)


![image](https://user-images.githubusercontent.com/35992840/217835205-8f552484-aa8c-431f-be41-e2b327403c73.png)

![image](https://user-images.githubusercontent.com/35992840/217835030-464701bd-5994-4b7e-81b4-9012c077d700.png)




**main.tf**

```
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 4.16"
    }
  }

  required_version = ">= 1.2.0"
}

provider "aws" {
  region  = "us-west-2"
}

resource "aws_instance" "app_server" {
  ami           = "ami-830c94e3"
  instance_type = "t2.micro"

  tags = {
    Name = "ExampleAppServerInstance"
  }
}
```

### Simple Folder Structure 

![image](https://user-images.githubusercontent.com/35992840/217935439-36e1e9eb-6c10-4c8d-85d0-eaf2b78ac8c2.png)

### Complex Folder Structure
 
![image](https://user-images.githubusercontent.com/35992840/217935335-c9b77537-3e52-43d6-aa40-3b3330b3eee3.png)

**Give Terraform files logical names**
```
main.tf: contains all providers, resources and data sources
variables.tf: contains all defined variables
output.tf: contains all output resources
```

```
provider.tf: contains the terraform block and provider block
data.tf: contains all data sources
variables.tf: contains all defined variables
locals.tf: contains all local variables
output.tf: contains all output resources
```
