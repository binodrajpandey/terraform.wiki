### Steps to provision an EC2 instance. 

1) make a  new directory(can be named anything) and go inside the directory
```console
mkdir terraform && cd terraform
```

2) Paste this following code to a file called ec2.tf( can be anything.tf)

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

3) initialize the working directory for terraform
```console 
terraform init
```

4) Provision the ec2 with this command
```console
terraform apply
```

5) Log in to the AWS management console and navigate to the EC2 management console.  Check if the instance got provisioned in a given region.
Terraform also wrote some data into the terraform.tfstate file. This state file is extremely important; it keeps track of the IDs of created resources so that Terraform knows what it is managing. This file must be saved and distributed to anyone who might run Terraform. It is generally recommended to setup remote state when working with Terraform, to share the state automatically.
You can inspect the current state using
```console
 terraform show
```

7)Destroy the resources
```console
terraform destroy --auto-approve
```
8) If you want to update the resource, edit the terraform file and hit **terraform apply** command.