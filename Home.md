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

* We can set variables from **Enviroment values** or **CLI arguments**  or using a **Variable file**

So we can use as Enviromental values for setting a variable with the: 

```bash
TF_VAR_key=value terraform apply
```

for the **variable file**

```terraform
terraform apply -var-file=foo.tvars
```

#### Definition

We define variable as follows:  

```terraform
variable "key" {
    description = "just a test"
    type = "string"
    default = "test"
}

```
##### Parameters which define a variable we have:

* **type** which can be *string*, *list* and *map*
* **default** set a default value, if not set we will have to pass to the CLI somehow
* **description** readable explanation of the purpose

##### types of Variables

* **string** the standard variable, it is just a name.
* **list** parameters: it is just an arranged sequence of strings as: 

```terraform
variable "My_List" {
    description = "just a test"
    type = "list"
    default = ["test1", "test2"]
}
```
* **maps** provides a lookup table from string keys to string values. So as example we can use this to create a table of AMI images per region in AWS

```terraform
variable "My_map" {
    description = "just a test"
    type = "map"
    default = {
        "us-east1" = "ami-1234"
        "us-west1" = "ami-5678"
    }
}
```
* **bolean** just true/false

```terraform
variable "My_boolean" {
    description = "just a test"
    default = true
}
```

##### Nice example with Variables

```terraform
provider "aws" {
  access_key = "ACCESS_KEY"
  secret_key = "SECRET_KEY"
  region     = "us-east-1"
}

variable "ava_zones" {
  default = ["us-east-1a", "us-east-1b"]
}

resource "aws_instance" "example" {
  count                 = ${length(var.ava_zones)}"
  availability_zone     = "${var.ava_zones[count.index]}"
  ami                   = "ami-07585467"
  instance_type         = "t2.micro"
}

```
* So like this we can see that we specify a list of AZ called ava_zones, in each of which we will create 1 EC2

### Outputting Variables
How to output the data created to  other tools for example.

#### Output attributes

* These highlight values that tells terraform what data is important. 
* This data is outputted with the *terraform apply*
* We can query the data with the *terraform show*

#### output block
This block will just print some info we want as for example: 

```terraform
output NAME {
    description = "another thing"
    value = Something   
}
```
* This output block can configure different **output variables**

##### output parameters

* **value**  (*string/map/list/boolean*) and it's **required** because indicate the value of the output
* **description**(*string*)used to document
* **depends_on** (*list*) creates dependencies
* **sensitive**(*boolean*) will tell if it's sensitive material or not. For example a password.

**Example**

```terraform
provider "aws" {
  access_key = "ACCESS_KEY"
  secret_key = "SECRET_KEY"
  region     = "us-east-1"
}

resource "aws_instance" "frontend" {
  ami                   = "ami-66506c1c"
  instance_type         = "t2.micro"
}

resource "aws_instance" "backend" {
  count                 = 2
  ami                   = "ami-66506c1c"
  instance_type         = "t2.micro"
}

output "frontend_ip" {
  value = "${aws_instance.frontend.public_ip}"
}

output "backend_ips" {
  value = "${aws_instance.backend.*.public_ip}"
}

```
So we can see that the output **backend_ips** will show the IPs of the two machines created that's why we have *${aws_instance.backend.*.public_ip}* 


## Beyond basics

### Interpolation Expressions

#### What they are?
Special values that can be embedded within Terraform strings, this values are interpolated in the way:

```
${var.foo}
```
So we can reference variable foo, call functions, resource attributes... 

#### Variable reference
The interpolation expressions can be used as variables references:
*for strings*
```
${var.foo}
```
*for maps*
```
${var.amis["us-east-1"]
```
*For userlist variables* 
```
${var.sufnet} or ${var.subnets[idx]}
```

* We can referecnce an AWS instance

```
${aws_instance.web.id}
```
Even we can refer to the whole list of the all attributes, using the splat **\*** :
```
${aws_instance.web.*.id}
```
* We can reference ourselves as:

```
${self.private_ip}
```

#### Conditionals

We can use use conditionals in the final value with  interpolation expressions, so we can use or not some resource via *COUNT* setting.

The syntax is like this:

**CONDITION**  **?**  **TRUE_VALUE RETURNED**  : **FALSE_VALUE RETURNET**

```terraform
resource "aws_instance" "vpn" {

    count = "${var.something ? 1 : 0"}
}
```
So the example will be executed just whenever ${var.something} = true

#### Built-in functions

##### Concat
Blend two or more lists into one
```
concat(list1,list2)
```

##### Join

Join the delimeter to the list to make a new string

```
join(",", aws_instance.foo.*.id)
```

##### Contains

Replies true if a list contains the specific element or false if not

```
contains(var.list_of_strings, "element")
```

##### Merge
Returns a combination of 2 of more *maps*

```
${merge(map("a","b"),map("c","d")}
```
This will return {"a":"b", "c":"d"}

###### Length 
Return size of strings, lists or maps:
```
${lenght(split(",","a,b,c"))}
```
* returns 3

```
${lenght(map("key","val"))}
```
* returns 1

##### Replace
on a specific string, **ALL** instances of specified pattern will be replace with certain value as for example:

```
${replace("cocomalaca","coco","caca")}
```
* will return cacamalaca

#### Console Commands

```
terraform console [options] dir
```

It is a great tool for debugging, overall it's really nice to use for seeing if the interpolations are working properly without running the plan over and over again.