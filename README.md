
## AWS EC2 Web Server Project

This project demonstrates how to deploy and manage a simple web server using Amazon EC2. It covers launching an EC2 instance, configuring networking and security, automating setup with user data, and performing maintenance operations.

### 🔧 Key Tasks
1. **Launch EC2 Instance**
   - Used Amazon Linux 2023 AMI
   - Configured t3.micro instance with user data to install and start Apache web server
   - Enabled termination protection

2. **Monitor Instance**
   - Viewed system logs and CloudWatch metrics
   - Verified successful installation of the web server

3. **Configure Security Group**
   - Updated inbound rules to allow HTTP (port 80) access
   - Verified the web server via public IP in browser

4. **Resize Instance**
   - Stopped instance and changed type from t3.micro → t3.small
   - Increased EBS volume size from 8 GiB → 10 GiB

5. **Test Termination Protection**
   - Attempted to terminate instance (blocked)
   - Disabled termination protection and deleted the instance

### 🧠 Skills Demonstrated
- Amazon EC2
- Amazon EBS
- AWS Security Groups
- User Data scripting (bash)
- CloudWatch monitoring
- AWS Management Console
- Basic web server configuration (Apache)

### 🖥️ Output
Simple webpage served via EC2 public IP:
`Hello From Your Web Server!`

---

This project was part of my AWS Skill Builder practical labs to strengthen my understanding of cloud infrastructure management.
