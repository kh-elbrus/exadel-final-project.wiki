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
  - `OS: Ubuntu` - Jenkins Agent
  - `OS: CentOS` - Grafana
- `eip` - elastic ip
- `security group`
  - `incoming access`:
    - Web: 22, 80, 443
    - Jenkins: 22, 80, 443, 8080, 50000
    - Jenkins agent: all
    - Grafana: 22, 80, 443, 3000
  - `outgoing`:
    - Web: all access to the internet
    - Jenkins: all access to the internet
    - Jenkins agent: all access to the internet
    - Grafana: all access to the internet
- internet gateway
- route table
- route table association 
- `subnet` - 10.0.1.0/24
- vpc

👉 [Terraform source code](https://github.com/kh-elbrus/exadel-final-project/tree/main/terraform)

All instances have access to the Internet and can communicate with each other.

![Architecture](./src/iac/img1.png)
![Web panel](./src/iac/img2.png)
![Internet access](./src/iac/img3.png)
