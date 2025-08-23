# 🚀 Ansible Automation for Nginx Website Deployment

This repository demonstrates how to deploy a website on an AWS EC2 instance using **Ansible** and **Nginx**.  
Follow the steps below to set up your inventory, test the connection, and deploy your website.

---

## 📌 Step 1: Create Inventory File and Test Connection

Create a file named **`inventory.ini`** and add your EC2 server details:

```ini
[ec2]
13.201.28.226 ansible_user=ubuntu ansible_ssh_private_key_file=/home/ubuntu/abc.pem
