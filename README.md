# Migration-of-Local-MySQL-Server-to-AWS-RDS
Migration of a locally hosted MySQL-compatible database to Amazon RDS using AWS EC2, MariaDB, and database backup and restore commands.  


## Project Overview
This project demonstrates the migration of a locally hosted MariaDB/MySQL-compatible database to Amazon RDS using AWS services.
The project uses an Amazon EC2 instance to host the local database, creates a database backup using `mysqldump`, and imports the backup into Amazon RDS.

## Technologies Used
- Amazon EC2
- Amazon RDS
- AWS Security Groups
- Linux (Amazon Linux 2023)
- MariaDB 10.5
- MySQL Commands
- Git Bash
- SSH

## Project Architecture
Local Database (MariaDB on EC2) → Database Backup → SQL Dump File → Amazon RDS → Database Verification

## Implementation Steps

### 1. Create EC2 Instance
- Launch an EC2 instance using Amazon Linux 2023.
- Configure the required security group rules.
<img width="753" height="134" alt="image" src="https://github.com/user-attachments/assets/05bf3abe-e631-4b4d-a345-675dadfba613" />

### 2. Connect to EC2
- Connect to the EC2 instance using SSH through Git Bash.
- Configure the private key permissions.
<img width="753" height="116" alt="image" src="https://github.com/user-attachments/assets/4629e371-259f-48cd-b8bf-92040336dee2" />
<img width="753" height="377" alt="image" src="https://github.com/user-attachments/assets/3e2177e4-1569-4b9c-92cf-d519fd94a100" />

### 3. Install MariaDB
```bash
sudo yum install mariadb105-server -y
```
<img width="753" height="309" alt="image" src="https://github.com/user-attachments/assets/b9c631e2-0026-4af4-a9fe-6ae1457ad61f" />

### 4. Start MariaDB Service
```bash
sudo systemctl start mariadb
sudo systemctl enable mariadb
```
<img width="752" height="83" alt="image" src="https://github.com/user-attachments/assets/f62c1dc5-3b37-46c0-8ce7-186c830a9c65" />
<img width="707" height="156" alt="image" src="https://github.com/user-attachments/assets/69a1c98a-a9dd-4e1c-950a-beaa7233e5fc" />


### 5. Create Database
```sql
CREATE DATABASE students;
USE students;
```


### 6. Create Student Table
```sql
CREATE TABLE student_details (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    age INT,
    email VARCHAR(100),
    course VARCHAR(100),
    city VARCHAR(50)
);
```
<img width="472" height="257" alt="image" src="https://github.com/user-attachments/assets/bfd0eee8-1ee4-4ae8-8dbc-1135d38a17e8" />
<img width="742" height="157" alt="image" src="https://github.com/user-attachments/assets/46066af2-a9ac-438d-ae51-5b3283580e83" />
<img width="718" height="188" alt="image" src="https://github.com/user-attachments/assets/07f60055-5281-4aaa-ae3d-e1989da6729b" />


### 7. Create Amazon RDS Instance
- Create an Amazon RDS database instance.
- Configure database credentials and networking.
- Configure connectivity from EC2 to RDS.
<img width="753" height="166" alt="image" src="https://github.com/user-attachments/assets/17d22004-1668-4732-8a72-f2116ea0afb5" />

### 8. Connect to Amazon RDS
Connect to RDS using its endpoint:
```bash
mysql -h <RDS-ENDPOINT> -u admin -p --ssl
```
<img width="753" height="361" alt="image" src="https://github.com/user-attachments/assets/2d3f6654-a368-400c-8b72-81d692391ae9" />
<img width="753" height="83" alt="image" src="https://github.com/user-attachments/assets/93fb9b2b-0a22-4a6c-9113-677fe14e42c2" />


### 9. Verify Local Database
```sql
SHOW DATABASES;
USE students;
SHOW TABLES;
SELECT * FROM student_details;
```
<img width="723" height="767" alt="image" src="https://github.com/user-attachments/assets/b5004709-b5e3-4ca6-8e05-40562d721d0b" />

### 10. Create Database Backup
```bash
sudo mysqldump students > students.sql
```
<img width="582" height="47" alt="image" src="https://github.com/user-attachments/assets/e3fa786d-f10e-4448-a6fc-2c72a28d528b" />

### 11. Verify Backup File
```bash
ls -lh students.sql
```
<img width="525" height="57" alt="image" src="https://github.com/user-attachments/assets/ae87d1d5-732d-4dd5-bd7a-5066904d88fd" />


### 12. Create Database in RDS
```bash
mysql -h <RDS-ENDPOINT> -u admin -p --ssl -e "CREATE DATABASE studentdb;"
```
<img width="752" height="46" alt="image" src="https://github.com/user-attachments/assets/39954e89-2062-40fc-8bdc-782b8d00e660" />

### 13. Import Database into RDS
```bash
mysql -h <RDS-ENDPOINT> -u admin -p --ssl studentdb < students.sql
```

<img width="752" height="49" alt="image" src="https://github.com/user-attachments/assets/e6c40ea0-772a-48b5-a729-623e54bfe826" />



### 14. Verify Migration
```bash
mysql -h <RDS-ENDPOINT> -u admin -p --ssl -e "USE studentdb; SHOW TABLES; SELECT * FROM student_details;"
```
<img width="752" height="232" alt="image" src="https://github.com/user-attachments/assets/7cea85a7-d58a-4223-aee2-4eb07b1ba54c" />

## Project Outcome
Successfully migrated the student database from the EC2-hosted MariaDB server to Amazon RDS.

Verified the migrated database by checking the tables and retrieving student records from the RDS instance.

## Key Learnings
- Creating and configuring EC2 instances.
- Connecting to Linux servers using SSH.
- Installing and managing MariaDB services.
- Creating databases and tables.
- Configuring AWS RDS connectivity.
- Creating database backups using mysqldump.
- Importing and verifying databases in Amazon RDS.

## AWS Services
Amazon EC2 | Amazon RDS | Security Groups
