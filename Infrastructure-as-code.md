# Infrastructure as a code

![Banner](https://www.turbogeek.co.uk/wp-content/uploads/2018/11/hashicorp-terraform-banner.png)

## Terraform 

Terraform is an infrastructure as code tool that lets you define both cloud and on-prem resources in human-readable configuration files that you can version, reuse, and share. You can then use a consistent workflow to provision and manage all of your infrastructure throughout its lifecycle. Terraform can manage low-level components like compute, storage, and networking resources, as well as high-level components like DNS entries and SaaS features.

Useful resources: 

- [Documentation](https://www.terraform.io/docs)
- [Official blog](https://www.hashicorp.com/blog/products/terraform)
- [Terraform & Github actions](https://github.com/hashicorp/setup-terraform)
- [Terraform community cheat sheet](https://github.com/dohsimpson/terraform-doc-pdf)
- [Terraform best practices](https://www.terraform-best-practices.com/code-structure) 
- [Awesome terraform](https://github.com/shuaibiyy/awesome-terraform)

## Terraform architecture

This is our built architecture. Our team execute the terraform code and uses the AWS provider to create the various components:

- three instance
  - `OS: Ubuntu 20.04` - Web App
  - `OS: CentOS` - Jenkins
  - `OS: CentOS` - Grafana
- eip
- security group
- internet gateway 
- route table 
- route table association 
- subnet
- vpc

All instances have access to the Internet and can communicate with each other.

// TODO: Add detail information about security groups & rules 

![Architecture](./src/iac/img1.png)

// TODO: Add screenshot - aws management panel

// TODO: Add screenshot - ping each instance & internet resources
