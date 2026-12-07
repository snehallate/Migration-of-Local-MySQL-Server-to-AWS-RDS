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

### 2. Connect to EC2
- Connect to the EC2 instance using SSH through Git Bash.
- Configure the private key permissions.

### 3. Install MariaDB
```bash
sudo yum install mariadb105-server -y
```

### 4. Start MariaDB Service
```bash
sudo systemctl start mariadb
sudo systemctl enable mariadb
```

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

### 7. Create Amazon RDS Instance
- Create an Amazon RDS database instance.
- Configure database credentials and networking.
- Configure connectivity from EC2 to RDS.

### 8. Connect to Amazon RDS
Connect to RDS using its endpoint:
```bash
mysql -h <RDS-ENDPOINT> -u admin -p --ssl
```

### 9. Verify Local Database
```sql
SHOW DATABASES;
USE students;
SHOW TABLES;
SELECT * FROM student_details;
```

### 10. Create Database Backup
```bash
sudo mysqldump students > students.sql
```

### 11. Verify Backup File
```bash
ls -lh students.sql
```

### 12. Create Database in RDS
```bash
mysql -h <RDS-ENDPOINT> -u admin -p --ssl -e "CREATE DATABASE studentdb;"
```

### 13. Import Database into RDS
```bash
mysql -h <RDS-ENDPOINT> -u admin -p --ssl studentdb < students.sql
```

### 14. Verify Migration
```bash
mysql -h <RDS-ENDPOINT> -u admin -p --ssl -e "USE studentdb; SHOW TABLES; SELECT * FROM student_details;"
```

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
