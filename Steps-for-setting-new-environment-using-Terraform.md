## Prerequisites


* Go to terraform repo and clone code to local machine 

* https://github.com/enercent/true_power_terraform.git

## Modification of resources names for new environment 

## Modification  provider.tf

* First go to `provider.tf` file and add `subscription_id` `tenant_id` `client_id` `client_secret`

* Above values are found in `azure portal`

* Save file without changing  any other values

## Modification of main.tf file 

* Go to main.tf file  

* Modify all names ending with environment to name of new environment 

* For example we making change for keltron pre-production  environment 

* It should be like `tp-vnet-dev` to `keltron-vnet-pre-production`

* Also change user and password in Postgres module

* Keep all remaining values unchange

* Save the file 

## Creation of First set resources 

* Open new terminal in same folder and run following commands

* Initialise  terraform

```
terraform init
```
* Then use plan command it will all sources which are going to be create 

```
terraform plan
```
* Then use apply command to create resources 

```
terraform apply
```
* It will again all sources which are going to be create and ask for permission

* you have type `yes` in terminal 

```
yes
```
* It will creation all resources one by one and take around 15 minutes time.

* After it is done you can able see `Apply complete!` in terminal 

* Go to azure portal cross check  all resources 

## Modifications  of Second set resources names

* First you need go to `extra-resources` folder 

* Copy `provider.tf` file from first set resources to second set resources 

* Then go to `main.tf` file and change storage account name and names of `vnet_gateway` module and save it.

* Then go `terraform.tfvars` file and modify names as firstset of resources group and save it. 

## Creation of Second set resources 

* Open new terminal in extra resources folder and run following commands

* Initialise  terraform

```
terraform init
```
* Then use plan command it will all sources which are going to be create 

```
terraform plan
```
* Then use apply command to create resources 

```
terraform apply
```
* It will again all sources which are going to be create and ask for permission

* you have type `yes` in terminal 

```
yes
```
* It will creation all resources one by one and take around 15 minutes time.

* After it is done you can able see `Apply complete!` in terminal 

* Go to azure portal cross check  all resources 


