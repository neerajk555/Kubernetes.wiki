### Terraform Command Lines

**Terraform CLI tricks**

> `terraform -install-autocomplete`  _#Setup tab auto-completion, requires logging back in_

**When you need a quick reference guide, you can always pull up Terraform’s built-in command-line documentation. There are a couple of commands for doing that:**

> `terraform`

> `terraform -h`

> `terraform --help`

**Format and Validate Terraform code**

> `terraform fmt`  _#format code per HCL canonical standard_

> `terraform validate` _ #validate code for syntax_

> `terraform validate -backend=false`  _#validate code skip backend validation_

**Initialize your Terraform working directory**

> `terraform init` _#initialize directory, pull down providers_

> `terraform init -get-plugins=false` _#initialize directory, do not download plugins_

> `terraform init -verify-plugins=false` _#initialize directory, do not verify plugins for Hashicorp signature_

**Plan, Deploy and Cleanup Infrastructure**

> `terraform apply --auto-approve`  _#apply changes without being prompted to enter “yes”_

> `terraform destroy --auto-approve` _#destroy/cleanup deployment without being prompted for “yes”_

> `terraform plan -out plan.out`  _#output the deployment plan to plan.out_

> `terraform apply plan.out` _ #use the plan.out plan file to deploy infrastructure_

> `terraform plan -destroy`  _#outputs a destroy plan_

> `terraform apply -target=aws_instance.my_ec2`  _#only apply/deploy changes to the targeted resource_

> `terraform apply -var my_region_variable=us-east-1`  _#pass a variable via command-line while applying a configuration_

> `terraform apply -lock=true`  _#lock the state file so it can’t be modified by any other Terraform apply or modification action(possible only where backend allows locking)_

> `terraform apply refresh=false`  _#do not reconcile state file with real-world resources(helpful with large complex deployments for saving deployment time)_

> `terraform apply --parallelism=5`  _#number of simultaneous resource operations_

> `terraform refresh`  _#reconcile the state in Terraform state file with real-world resources_

> `terraform providers`  _#get information about providers used in current configuration_

**Terraform Workspaces**

> `terraform workspace new mynewworkspace`  _#create a new workspace_
> `terraform workspace select default`  _#change to the selected workspace_
> `terraform workspace list`  _#list out all workspaces_

**Terraform State Manipulation**

> `terraform state show aws_instance.my_ec2`  _#show details stored in Terraform state for the resource_

> `terraform state pull > terraform.tfstate` _#download and output terraform state to a file_

> `terraform state mv aws_iam_role.my_ssm_role module.custom_module` _#move a resource tracked via state to different module_

> `terraform state replace-provider hashicorp/aws registry.custom.com/aws`  _#replace an existing provider with another_

> `terraform state list`  _#list out all the resources tracked via the current state file_

> `terraform state rm  aws_instance.myinstace`  _#unmanage a resource, delete it from Terraform state file_


**Terraform Import And Outputs**

> `terraform import aws_instance.new_ec2_instance i-abcd1234`  _#import EC2 instance with id i-abcd1234 into the Terraform resource named “new_ec2_instance” of type “aws_instance”_

> `terraform import 'aws_instance.new_ec2_instance[0]' i-abcd1234`  _#same as above, imports a real-world resource into an instance of Terraform resource_

> `terraform output ` _ #list all outputs as stated in code_
> `terraform output instance_public_ip`   _# list out a specific declared output_
> `terraform output -json`  _#list all outputs in JSON format_

**Terraform Miscelleneous commands**

> `terraform version`  _#display Terraform binary version, also warns if version is old_
> `terraform get -update=true`   _#download and update modules in the “root” module._

**Terraform Console(Test out Terraform interpolations)**

> `echo 'join(",",["foo","bar"])' | terraform console`  #echo an expression into terraform console and see its expected result as output

> `echo '1 + 5' | terraform console`  _#Terraform console also has an interactive CLI just enter “terraform console”_

> `echo "aws_instance.my_ec2.public_ip" | terraform console`  _#display the Public IP against the “my_ec2” Terraform resource as seen in the Terraform state file_

**Terraform Graph(Dependency Graphing)**

> `terraform graph | dot -Tpng > graph.png`  _#produce a PNG diagrams showing relationship and dependencies between Terraform resource in your configuration/code_

**Terraform Taint/Untaint(mark/unmark resource for recreation -> delete and then recreate)**

> `terraform taint aws_instance.my_ec2`  _#taints resource to be recreated on next apply_

> `terraform untaint aws_instance.my_ec2`  _ #Remove taint from a resource_

> `terraform force-unlock LOCK_ID`  _#forcefully unlock a locked state file, LOCK_ID provided when locking the State file beforehand_

**Terraform Cloud**

> `terraform login ` _ #obtain and save API token for Terraform cloud_

> `terraform logout` _ #Log out of Terraform Cloud, defaults to hostname app.terraform.io_






