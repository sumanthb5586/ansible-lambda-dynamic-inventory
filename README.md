<div align="center">

# Ansible Lambda Dynamic Inventory

<p><strong>AWS EC2 DYNAMIC INVENTORY · SSM AUTOMATION · ANSIBLE</strong></p>

<img src="https://img.shields.io/badge/Ansible-1E293B?style=for-the-badge&logo=ansible&logoColor=60A5FA" alt="Ansible" />
<img src="https://img.shields.io/badge/AWS_Lambda-1E293B?style=for-the-badge&logo=awslambda&logoColor=60A5FA" alt="AWS Lambda" />
<img src="https://img.shields.io/badge/Python-1E293B?style=for-the-badge&logo=python&logoColor=60A5FA" alt="Python" />

</div>

---

## Overview

Automates Ansible playbook execution on AWS EC2 instances using an EC2 dynamic inventory plugin (`aws_ec2.yml`) and an AWS Lambda function (`lambda`) that triggers `ansible-playbook` via AWS Systems Manager (`SSM`).

## Files

| File | Description |
| :--- | :--- |
| `aws_ec2.yml` | Ansible AWS EC2 dynamic inventory configuration targeting `us-east-1`, filtering running instances with `tag:Name=target`, and grouping by `tags.Name` and `tags.Role`. |
| `lambda` | Python AWS Lambda handler using `boto3` (`ssm.send_command` with `AWS-RunShellScript`) to run `ansible-playbook t.yml` on the target Ansible control instance. |
