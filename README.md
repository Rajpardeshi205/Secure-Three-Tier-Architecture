# Secure & Highly Available Three-Tier Infrastructure

# **1. Project Overview**

Designed And Implemented A Secure Three-Tier Web Application Architecture On AWS To Demonstrate Enterprise-Grade Cloud Infrastructure, Network Segmentation, Application Hosting, And Database Integration. The Project Utilizes Amazon VPC, Public And Private Subnets, EC2 Instances, NGINX Reverse Proxy, Apache Tomcat Application Server, And Amazon RDS MariaDB To Create A Scalable And Secure Web Application Environment.

The Architecture Ensures That Application And Database Resources Remain Isolated Within Private Subnets While Internet Traffic Is Securely Routed Through A Public-Facing Proxy Layer.

The application follows a **3-Tier Architecture**:

**1. Presentation Layer (Proxy Server)**

- Configured using **Nginx**
- Works as a **Reverse Proxy**
- Handles incoming client requests
- Routes traffic securely to application servers

**2. Application Layer (App Server)**

- Hosted on **Apache Tomcat**
- Deploys the **Java-based application**
- Processes business logic
- Runs inside private subnet for enhanced security

**3. Database Layer**

- Configured using **Amazon RDS**
- Stores application data securely
- Runs in private subnet
- Restricted database access

# 2. Architecture

![ChatGPT Image Jun 14, 2026, 05_53_56 PM.png](/Images/ChatGPT_Image_Jun_14_2026_05_53_56_PM.png)

## The architecture is designed to ensure:

- High Availability
- Scalability
- Secure Communication
- Network Isolation
- Cost Optimization
- Monitoring & Reliability

# 3. Steps

## 1. Go To VPC

![image.png](/Images/image.png)

### 1.1 Create VPC → Name → `Three-Tier-VPC`, IPv4 CIDR → `10.0.0.0/16` → Click Create VPC

![image.png](/Images/image%201.png)

![image.png](/Images/image%202.png)

## 2. Go To Subnet

![image.png](/Images/image%203.png)

### 2.1 Create Subnet → VPC ID → `Three-Tier-VPC`

![image.png](/Images/image%204.png)

### 2.2 Subnet 1 → Name → `Public-Subnet`, AZ → `us-east-1a`, IPv4 CIDR Block → `10.0.0.0/20`

![image.png](/Images/image%205.png)

### 2.3 Subnet 2 → Name → `Private-Subnet-1`, AZ → `us-east-1b`, IPv4 CIDR Block → `10.0.16.0/20`

![image.png](/Images/image%206.png)

### 2.4 Subnet 3 → Name → `Private-Subnet-2`, AZ → `us-east-1c`, IPv4 CIDR Block → `10.0.32.0/20` → Click Create Subnet

![image.png](/Images/image%207.png)

### 2.5 Make `Public-Subnet` Public

![image.png](/Images/image%208.png)

#### 2.5.1 Select `Public-Subnet` → Click Actions → Edit Subnet Settings

![image.png](/Images/image%209.png)

#### 2.5.2 Enable Auto-Assign Public IPv4 Address → Save

![image.png](/Images/image%2010.png)

## 3. Go To Internet Gateway

![image.png](/Images/image%2011.png)

### 3.1 Create Internet Gateway → Name → `Three-Tier-IGW` → Click Create Internet Gateway

![image.png](/Images/image%2012.png)

### 3.2 Click On Attach To VPC

![image.png](/Images/image%2013.png)

#### 3.2.1 Attach `Three-Tier-VPC` → Click Attach Internet Gateway

![image.png](/Images/image%2014.png)

![image.png](/Images/image%2015.png)

## 4. Go To NAT Gateway

![image.png](/Images/image%2016.png)

### 4.1 Create NAT Gateway → Name → `Three-Tier-NAT`, Availability Mode → `Zonal`, Subnet → `Public-Subnet`, Allocation Elastic IP

![image.png](/Images/image%2017.png)

![image.png](/Images/image%2018.png)

## 5. Go To Route Table

![image.png](/Images/image%2019.png)

### 5.1 Change Name To `Pubic-RT` → Click On Route Table ID

![image.png](/Images/image%2020.png)

#### 5.1.1 Click On Edit Route Table

![image.png](/Images/image%2021.png)

#### 5.1.2 Add Internet Gateway → `Three-Tier-IGW` → Click Save Changes

![image.png](/Images/image%2022.png)

### 5.2 Create Route Table → Name → `Private-RT`, VPC → `Three-Tier-VPC` → Click Create Route Table

![image.png](/Images/image%2023.png)

#### 5.2.1 Click On Edit Route Table

![image.png](/Images/image%2024.png)

#### 5.2.2 5.1.2 Add NAT Gateway → `Three-Tier-NAT` → Click Save Changes

![image.png](/Images/image%2025.png)

#### 5.2.3 Click On Subnet Association → Edit Subnet Associations

![image.png](/Images/image%2026.png)

#### 5.2.4 Select `Private-Subnet-1` & `Private-Subnet-2` → Click Save Associations

![image.png](/Images/image%2027.png)

![image.png](/Images/image%2028.png)

![image.png](/Images/image%2029.png)

![image.png](/Images/image%2030.png)

## 6. Go To EC2

![image.png](/Images/image%2031.png)

### 6.1 Go To Security Groups

![image.png](/Images/image%2032.png)

#### 6.1.1 Create Security Group → Name → `Three-Tier-SG`, VPC → `Three-Tier-VPC`, Inbound Rule → SSH(`22`), HTTP(`80`), MYSQL/AURORA(`3306`), TOMCAT(`8080)` → Click Create Security Groups

![image.png](/Images/image%2033.png)

## 7. Go To RDS

![image.png](/Images/image%2034.png)

## 7.1 Create Database → Full Configuration

![image.png](/Images/image%2035.png)

#### 7.1.1 Engine → `MariaDB`, DB Creation Method → `Full Configuration`

![image.png](/Images/image%2036.png)

#### 7.1.2 Configuration → DB Instance Size → `Free Tier`, DB Name → `Three-Tier-RDS`, Credentials Management → `Self Managed` → Click Create Database

![image.png](/Images/image%2037.png)

#### 7.1.3 VPC → `Three-Tier-VPC`, Public Access → `No`, Security Group → `Three-Tier-SG`, AZ → `us-east-1c`

![image.png](/Images/image%2038.png)

![image.png](/Images/image%2039.png)

![image.png](/Images/image%2040.png)

## 8. Go To EC2

![image.png](/Images/image%2041.png)

### 8.1 Create 3 Instance

#### 8.1.1 Instance 1 → Name → `Proxy`

![image.png](/Images/image%2042.png)

![image.png](/Images/image%2043.png)

![image.png](/Images/image%2044.png)

![image.png](/Images/image%2045.png)

#### 8.1.2 Instance 2 → Name → `App`

![image.png](/Images/image%2046.png)

![image.png](/Images/image%2047.png)

![image.png](/Images/image%2048.png)

![image.png](/Images/image%2049.png)

#### 8.1.3 Instance 2 → Name → `DB-Connect`

![image.png](/Images/image%2050.png)

![image.png](/Images/image%2051.png)

![image.png](/Images/image%2052.png)

![image.png](/Images/image%2053.png)

## 9. Connect Servers

### 9.1 Copy Key Pair (.pem File) From Local Machine To `Proxy`

```jsx
scp -i Raj-Virginia-Key.pem Raj-Virginia-Key.pem ec2-user@100.31.122.118:/home/ec2-user

scp -i <your_key_name> <local_machine_file> <your_server_name>@<ip_address>:<servers_home_path>
```

![image.png](/Images/image%2054.png)

### 9.2 Now Connect To `Proxy`Using ssh Command

```jsx
ssh -i "Raj-Virginia-Key.pem" ec2-user@100.31.122.118
```

![image.png](/Images/image%2055.png)

### 9.3 Connect `App` From `Proxy`

```jsx
 sudo ssh -i Raj-Virginia-Key.pem ec2-user@10.0.30.208
```

![image.png](/Images/image%2056.png)

### 9.4 Connect `DB` From `Proxy`

```jsx
 sudo ssh -i Raj-Virginia-Key.pem ec2-user@10.0.34.52
```

![image.png](/Images/image%2057.png)

### 9.5 In `Proxy` Server

#### 9.5.1 Update & Install

```jsx
sudo yum update
```

```jsx
 sudo yum install nginx -y
```

```jsx
 sudo systemctl start nginx
```

```jsx
 sudo systemctl enable nginx
```

#### 9.5.2 Go To Config

```jsx
cd / etc / nginx;
```

```jsx
 sudo vim nginx.conf
```

```jsx
 Add ->
 location /{
                proxy_pass http://10.0.30.208:8080;
        }

```

![image.png](/Images/image%2058.png)

```jsx
 sudo systemctl restart nginx
```

### 9.6 In `App` Server

```jsx
sudo yum update
```

```jsx
sudo yum install java -y
```

#### 9.6.1 Update Tomcat To Version 9 → Extract The Tar File On `/opt`

```jsx
sudo wget https://dlcdn.apache.org/tomcat/tomcat-9/v9.0.118/bin/apache-tomcat-9.0.118.tar.gz
```

![image.png](/Images/image%2059.png)

```jsx
 sudo tar -xvzf apache-tomcat-9.0.118.tar.gz -C /opt
```

![image.png](/Images/image%2060.png)

#### 9.6.2 Rename The File

```jsx
 sudo mv apache-tomcat-9.0.118/ apache-tomcat
```

![image.png](/Images/image%2061.png)

```jsx
cd apache-tomcat/
```

![image.png](/Images/image%2062.png)

### 9.7 Switch To Root User

```jsx
sudo - i;
```

#### 9.7.1 Go To Bin Folder In `Apache-tomcat`

```jsx
cd / opt / apache - tomcat / bin;
```

![image.png](/Images/image%2063.png)

#### 9.7.2 Start Tomcat

```jsx
 ./catalina.sh start
```

![image.png](/Images/image%2064.png)

#### 9.7.3 Go To Webapps Folder In `Apache-tomcat`

```jsx
cd ..
```

```jsx
cd webapps
```

![image.png](/Images/image%2065.png)

#### 9.7.4 Download Student Website

```jsx
 curl -O https://s3-us-west-2.amazonaws.com/studentapi-cit/student.war
```

![image.png](/Images/image%2066.png)

```jsx
cd student
```

![image.png](/Images/image%2067.png)

### 9.8 Go To `Proxy` Server

```jsx
exit;
```

#### 9.8.1 Nginx Config File

```jsx
cd / etc / nginx;
```

```jsx
sudo vim nginx.conf
```

#### 9.8.2 Add `/student/` in proxy_pass

![image.png](/Images/image%2068.png)

```jsx
sudo systemctl reload nginx
```

### 9.9 Go To `App` Server → Switch To Root User

```jsx
sudo - i;
```

#### 9.9.1 Go To Bin Folder In Tomcat & Start Tomcat Again

```jsx
cd / opt / apache - tomcat / bin;
```

```jsx
 ./catalina.sh stop
```

```jsx
 ./catalina.sh start
```

## 10. Copy Proxy Servers Public IP And Hit It On Browser

![image.png](/Images/image%2069.png)

## 11. Connect `DB` From `Proxy`

```jsx
 sudo ssh -i Raj-Virginia-Key.pem ec2-user@10.0.34.52

 pass -> ndHYhXnp30aUfslbj2S8
```

#### 11.1 Update & Install

```jsx
sudo yum update
```

```jsx
sudo yum install mariadb105-server -y
```

#### 11.2 Go To RDS Copy Code Snippets Link 1 & Link 2

![image.png](/Images/image%2070.png)

```jsx
curl -o global-bundle.pem https://truststore.pki.rds.amazonaws.com/global/global-bundle.pem
```

```jsx
mysql -h three-tier-rds.cg76gwemysw4.us-east-1.rds.amazonaws.com -P 3306 -u admin -p --ssl-verify-server-cert --ssl-ca=./global-bundle.pem
```

![image.png](/Images/image%2071.png)

### 11.3 Create Database

```jsx
create database studentapp;
```

![image.png](/Images/image%2072.png)

```jsx
use studentapp;
```

![image.png](/Images/image%2073.png)

### 11.4 Create Table

```jsx
CREATE TABLE if not exists students(student_id INT NOT NULL AUTO_INCREMENT,
student_name VARCHAR(100) NOT NULL,
student_addr VARCHAR(100) NOT NULL,
student_age VARCHAR(3) NOT NULL,
student_qual VARCHAR(20) NOT NULL,
student_percent VARCHAR(10) NOT NULL,
student_year_passed VARCHAR(10) NOT NULL,
PRIMARY KEY (student_id)
);
```

![image.png](/Images/image%2074.png)

```jsx
desc students;
```

![image.png](/Images/image%2075.png)

## 12. Go To `App` Server

### 12.1 Switch To Root User

```jsx
sudo - i;
```

### 12.2 Go To Tomcat Folder

```jsx
cd /opt/apache-tomcat/
```

![image.png](/Images/image%2076.png)

### 12.3 Install Connector In `/lib`

```jsx
cd lib
```

```jsx
 curl -O https://s3-us-west-2.amazonaws.com/studentapi-cit/mysql-connector.jar
```

![image.png](/Images/image%2077.png)

### 12.4 Go To Conf Folder

```jsx
cd ..
```

```jsx
cd conf
```

```jsx
vim context.xml
```

```jsx
Add -> Change Password To RDS Password -> ndHYhXnp30aUfslbj2S8 && Endpoint
 <Resource name="jdbc/TestDB" auth="Container" type="javax.sql.DataSource"
maxTotal="500" maxIdle="30" maxWaitMillis="1000"
username="admin" password="ndHYhXnp30aUfslbj2S8" driverClassName="com.mysql.jdbc.Driver"
url="jdbc:mysql://three-tier-rds1.cg76gwemysw4.us-east-1.rds.amazonaws.com:3306/studentapp?useUnicode=yes&amp;characterEncoding=utf8"/>

```

![image.png](/Images/image%2078.png)

### 12.5 Stop And Start Tomcat

```jsx
cd ..
```

```jsx
cd bin
```

```jsx
./catalina.sh stop
```

```jsx
./catalina.sh start
```

### 12.6 Go To `Proxy` Server → Restart Nginx

```jsx
 sudo systemctl restart nginx
```

## 13. Copy Proxy Servers Public IP → Hit On Browser

### 13.1 Fill The Form → Click Register

![image.png](/Images/image%2079.png)

![image.png](/Images/image%2080.png)

## 14. Go To `DB-Server`

### 14.1 Check MySQL

![image.png](/Images/image%2081.png)

![image.png](/Images/image%2082.png)

# **Conclusion**

This Project Successfully Demonstrates The Design And Deployment Of A Secure, Scalable, And Production-Oriented Three-Tier Web Application Architecture On AWS. By Leveraging Amazon VPC, Public And Private Subnets, EC2 Instances, NGINX Reverse Proxy, Apache Tomcat, And Amazon RDS MariaDB, The Infrastructure Achieves Strong Network Isolation, Secure Resource Access, And Efficient Application Delivery.

The Implementation Showcases Core Cloud Computing Concepts Such As Traffic Routing, Reverse Proxy Configuration, Private Database Deployment, Security Group Management, And Inter-Tier Communication. Overall, The Project Provides Hands-On Experience In Building Enterprise-Level Cloud Infrastructure And Highlights Best Practices For Deploying Modern Web Applications In AWS Environments.
