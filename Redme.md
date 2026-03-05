# AWS Data Migration Project

##  Project Title

**Data Migration in AWS: EC2 to Amazon RDS**

---

##  Project Overview

This project demonstrates how to migrate a database from an **Amazon EC2 instance** to **Amazon RDS** using **Linux command-line tools**. The migration process covers database backup, restore, validation, and application reconfiguration following AWS best practices.

---

##  Architecture Overview
![](./images/arcjitecture.png)

**Source:**

* Amazon EC2 (Linux)
* Self-managed Database (MariaDB)

**Target:**

* Amazon RDS (MariaDB)

**Flow:**

```
User/Application → EC2 Database → Backup → Amazon RDS → Application
```

---

##  Prerequisites

* EC2 instance with Linux OS
* Database installed on EC2 (MariaDB)
* Amazon RDS instance created
* Port **3306** allowed in Security Groups
* Database credentials available

---


---

##  Step-by-Step Data Migration 

 1️⃣ Verify Database Service on EC2

```bash
sudo systemctl start mariadb
sudo systemctl enable mariadb
```

2️⃣ Login to Database on EC2

 sudo mysql -u root -p



3️⃣ List Available Databases

```sql
SHOW DATABASES;
```
![](./images/mysql%20in%20traditional.png)

 4️⃣ Take Database Backup from EC2

```bash
mysqldump -u root -p myntra > myntra_bkp.sql
```
![](./images/Screenshot%202025-12-19%20142318.png)


 5️⃣ Connect to  RDS Database

```bash
mysql -h <rds-endpoint> -u admin -p
```
![](./images/connect%20to%20rds.png)

---

 6️⃣ Create Database on RDS

```sql
CREATE DATABASE rds-db;
EXIT;
```
![](./images/rds%20db.png)
---

 7️⃣ Restore Backup into RDS

```bash
mysql -h <rds-endpoint> -u admin -p myntra < myntra_bkp.sql



```sql
SHOW TABLES;
```
![](./images/rds%20monitered.png)


---

##  Conclusion

This project demonstrates a practical approach to migrating data from an EC2-hosted database to Amazon RDS using Linux commands. It is suitable for real-world AWS deployments, academic projects, and DevOps practice.






**Summary**    
This project focuses on migrating a database from an Amazon EC2 instance to Amazon RDS using Linux command-line tools. The migration process includes verifying the source database, taking a secure backup from EC2, restoring the data into RDS, validating data integrity, and updating the application to use the RDS endpoint. By moving to Amazon RDS, the project demonstrates improved database availability, scalability, security, and reduced operational overhead following AWS best practices.
