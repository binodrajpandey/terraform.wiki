## What is Terraform? 

Terraform is a tool made by Hashicorp for building, changing, and versioning infrastructure safely and efficiently. Terraform can manage existing and popular service providers ( aws, azure, Google cloud) as well as custom in-house solutions.

You can compare **Terraform** to **Cloudformation**
. They are simililar but at the same time have differences.

### Steps to provision an EC2 instance. 

1) Install terraform on mac

 ```console
brew install terraform
```
2) verify it.
```console
terraform version
```
The output should look like:
```
Terraform v0.12.9
+ provider.aws v2.28.1
```
2) make a  new directory(can be named anything) and go inside the directory
```console
mkdir terraform && cd terraform
```

3) Paste this following code to a file called ec2.tf( can be anything.tf)

#### minimal viable configuration

```HCL
provider "aws" {
  #access_key = "ACCESS_KEY_HERE"
  #secret_key = "SECRET_KEY_HERE"
  region     = "ap-northeast-1"
}

resource "aws_instance" "example" {
  ami           = "ami-0ff21806645c5e492"
  instance_type = "t2.micro"
}
```

4) initialize the working directory for terraform
```console 
terraform init
```

5) Provision the ec2 with this command
```console
terraform apply
```

6) Login to the AWS management console and navigate to the EC2 management console.  Check if the instance got provisioned


7) From your terminal/command prompt/ shell , destroy the resources
```console
terraform destroy --auto-approve
```
