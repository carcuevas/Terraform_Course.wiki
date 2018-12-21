# Terraform Course

## Basics

### Config file structure

#### HCL language
It's the fundamental of the configuration structure, is called Hashicorp Configuration Language.

* Terraform also can understand **JSON** configurations.

The sintax allows the hierarchy of sections (*resources,variables ...*)
It using **sections** to organize better the context and it will look better.

* We can use multi-lines strings with **here-doc** syntax using:

*<<EOF* and end with *EOF*

* We make list of **primitive** types as:

```terraform
["foo","bar","bor"]
```

* We make make key-values **maps** as:

```terraform
{"foo":"bar","bor":"bur"}
```

###  CLI and Common Executions

#### FORM 

```terraform
terraform init -upgrade our_directory
```


* This will plan the execution and it will log into a file which we can check before applying
```terraform
terraform plan -out=/path/to/logfile.log
```
  **the plan generated is no text format** 

* For applying the changes

```terraform
terraform apply /path/to/logfile.log
```

#### DESTROYING

* This will create a **destroy plan** and it will log into a file which we can check before applying

```terraform
terraform plan -out=/path/to/logfile.log destroy-plan
```

* This will execute the destroy plan

```terraform
terraform apply destroy-plan
```
* Destroy without the plan


```terraform
terraform destroy
```

#### OTHER COMMANDS

* Refresh and show, will query the provider for any resources, and it will update any additional parameter into the *state file*

```terraform
terraform refresh
```

* After we can look at the *state file* in a very nice way with:

```terraform
terraform show
```

* For debuggin we can use the following:

```terraform
terraform validate
```


### Resources
Resources are the most signficant element and as infrastructure component is what we will configure. Resouerces can be **low** and **high** level.

#### Metaparameters of resources

##### count
Can configure *multiple instances* of a resource as for example:

```terraform
resource "aws_instance" "Cocoa" {
  count = 2
  ami = "ami-bla300bla"
  instance_type = "t2.micro"
  }
```
This will create two instances

##### depends_on
Before create wait for dependency, actually the way we can specify is *resource_type*.*given_name*
```terraform
resource "aws_instance" "frontend" {
  depends_on = ["aws_instance.Cocoa"]
  ami = "ami-bla300bla"
  instance_type = "t2.micro"
  }
```

##### life cycle 
* create_before_destroy we are going to create new infra resource before the older one it gets destroyed.
 
 ```terraform
lifecyle {
  create_before_destroy = true    
}
```
* Also maybe we can prevent to destroy some of the infra we created, when destroy the rest.

 ```terraform
lifecyle {
  prevent_destroy = true    
}
```
##### Timeouts

We can set the amount of time to give a timeout error when creating and/or deleting infra.

 ```terraform
timeouts {
  create = "60m"
  delete = "2h"    
}
```


### Providers
Manage the life-cycle of resources: **create, read, update** and **delete**
They are normally as **IaaS** or **SaaS** services...
Actually there are up to 71 providers: AWS, Azure, Google Cloud, Kubernetes, OpenStack, Docker, RabbitMQ... 

#### initialization
We have to add the provider info into the configuration, and then after the:
```
terraform init
```
it will be downloaded the provider scripts as for example the *aws cli* and prepares it for its use.


#### Versions


#### multi-provider instance

We can have multiple configurations for an individual provider as for example if we want to **deploy into different regions or multiple hosts** for achiving this we have to:

* Add multiple providers blocks with type, but set the *alias* field with different names per instance.

```terraform
provider "aws" {
  access_key = "ACCESS_KEY"
  secret_key = "SECRET_KEY"
  region     = "us-east-1"
}

provider "aws" {
  access_key = "ACCESS_KEY"
  secret_key = "SECRET_KEY"
  alias      = "us-west-1"
  region     = "us-west-1"
}

resource "aws_instance" "us_west_example" {
  provider      = "aws.us-west-1"
  ami           = "ami-07585467"
  instance_type = "t2.micro"
}

resource "aws_instance" "us_east_example" {
  ami           = "ami-66506c1c"
  instance_type = "t2.micro"
}
```

* In the example we have a default provider which is **us-east-1** since we didn't specify an alias. Then after in the resource if we don't specify the provider it will take the *default one* as in *us_east_example*


### Variables

* Default value for a variable must be literal, **don't use any interpolation expressions**


### Outputting Variables
How to output the data created to  other tools for example.