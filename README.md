# AWS SSM Session Manager without VPC Endpoints 

Connect to private AWS EC2 instances using **AWS Systems Manager (SSM) Session Manager** without provisioning SSM VPC interface endpoints, routing outbound SSM agent traffic through a **NAT Gateway** and **Internet Gateway** to the public AWS SSM endpoint.

## Architecture Overview

![Architecture](/images/architecture.png)

A **User/Admin** initiates an SSM Session Manager connection through the **AWS SSM Public Endpoint**. Private EC2 instances inside `fe-vpc` (`10.0.0.0/16`) reach AWS SSM services over the public internet via their private route tables (`0.0.0.0/0 -> NAT`), a **NAT Gateway** in a public subnet, and an **Internet Gateway** (`0.0.0.0/0 -> frontend-igw`).

### Network & Compute Components

| Component | Name / CIDR | Role & Routing |
| :--- | :--- | :--- |
| **VPC** | `fe-vpc` (`10.0.0.0/16`) | Main VPC hosting public and private subnets |
| **Internet Gateway** | `frontend-igw` | Provides public internet connectivity for public subnets and NAT traffic |
| **Public Subnets** | `frontend-public-subnet-01` (`10.0.1.0/24`)<br>`frontend-public-subnet-02` (`10.0.2.0/24`)<br>`frontend-public-subnet-03` (`10.0.3.0/24`) | Hosts NAT Gateway (`frontend-public-subnet-01`) and public route table (`public-rtb-01`: `10.0.0.0/16 -> local`, `0.0.0.0/0 -> frontend-igw`) |
| **Private Subnets** | `frontend-private-subnet-01` (`10.0.253.0/24`)<br>`frontend-private-subnet-02` (`10.0.254.0/24`)<br>`frontend-private-subnet-03` (`10.0.255.0/24`) | Hosts private EC2 instances with private route tables (`10.0.0.0/16 -> local`, `0.0.0.0/0 -> NAT`) |
| **Private EC2 Instances** | `frontend_private_instance_01` (`10.0.253.73`)<br>`frontend_private_instance_02` (`10.0.254.195`)<br>`frontend_private_instance_03` | Private instances managed via SSM Session Manager without public IPs or SSM interface endpoints |
| **Security Group** | `frontend_session_manager_sg` | Attached to private EC2 instances; allows outbound traffic (`0.0.0.0/0` / all traffic) to reach SSM endpoints via NAT |
| **IAM Role & Profile** | `frontend-session-manager-role`<br>`frontend-session-manager-profile` | Grants EC2 instances permissions to communicate with SSM Session Manager |

### IAM Configuration

* **Instance Profile:** `frontend-session-manager-profile` attached to the private EC2 instances
* **IAM Role:** `frontend-session-manager-role` (`arn:aws:iam::949223898267:role/frontend-session-manager-role`)
* **Managed Policy:** `arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore`
* **Assume Role Trust Policy:** Allows `ec2.amazonaws.com` (`sts:AssumeRole`)

## Deployment & Verification

### 1. Clone & Deploy

```bash
git clone [https://github.com/MyatPwintNayChi/aws-ssm-without-vpcendpoint.git](https://github.com/MyatPwintNayChi/aws-ssm-without-vpcendpoint.git)
cd aws-ssm-without-vpcendpoint

terraform init
terraform plan
terraform apply

```



### 2. Install SessionManager Plugin on your laptop

```

https://docs.aws.amazon.com/systems-manager/latest/userguide/install-plugin-macos-overview.html

```

```

curl "https://s3.amazonaws.com/session-manager-downloads/plugin/latest/mac_arm64/session-manager-plugin.pkg" -o "session-manager-plugin.pkg"

```

```

sudo installer -pkg session-manager-plugin.pkg -target /

sudo ln -s /usr/local/sessionmanagerplugin/bin/session-manager-plugin /usr/local/bin/session-manager-plugin

```

```

rm -rf session-manager-plugin.pkg

```
### 3. Connect via Session Manager
Once the plugin installation finishes,
1. Open the **AWS Systems Manager Console** → **Explore nodes** and confirm your private instances appear under **Managed nodes** as online.
2. Start a session—no SSH key pair or public IP is needed.
3. Verify the SSM Agent status inside the session:
   
   ```bash
   systemctl status amazon-ssm-agent

![Manged_Nodes_Image](/images/managed_nodes.png)
![Session_history_Image](/images/session_history.png)



### Terraform Outputs


![Terraform_outputs](/images/outputs.png)


## To Connect to your private EC2 instances

### To connect to private instance 01 and 02

![SSM_session_for_private_instance_01and02](/images/ssm_session.png)

### When to choose without VPC Endpoints instead:
If your private instances already require a NAT Gateway for outbound internet access (such as pulling OS updates, packages, or container images) and strict air-gapped network isolation is not a compliance requirement. In dev, staging, or small-to-moderate multi-AZ environments, reusing an existing NAT Gateway to reach the public AWS SSM endpoints avoids paying hourly charges for three separate interface endpoints (ssm, ssmmessages, and ec2messages) across every Availability Zone while keeping the network setup simple with minimal data processing overhead.
