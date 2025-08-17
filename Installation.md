# Installation Guide  

# TaxCRM Installation Guide  
*Web application built on web2py framework with MySQL backend*

---

## 🛠 Prerequisites  
- **Python 3.8+** (with pip)  
- **MySQL 8.0+** (server and client libraries)  
- **web2py 2.24.1+**  
- **Git**  

---

## 🚀 Quick Installation (Development)  

### 1. Clone Repository  
```bash
git clone https://github.com/zjerryxie/TaxCRM.git
cd TaxCRM
```
### 2. Set Up web2py
#### Download and extract web2py
```bash
wget http://web2py.com/examples/static/web2py_src.zip
unzip web2py_src.zip
```
#### Install required Python packages
```bash
pip install -r requirements.txt
pip install mysqlclient  # MySQL adapter for Python
```

### 3. Configure MySQL Database
```bash
CREATE DATABASE taxcrm;
CREATE USER 'taxcrm_user'@'localhost' IDENTIFIED BY 'your_password';
GRANT ALL PRIVILEGES ON taxcrm.* TO 'taxcrm_user'@'localhost';
FLUSH PRIVILEGES;
```

### 4. Configure web2py
#### Edit web2py/applications/taxcrm/private/db.py:
```bash
db = DAL('mysql://taxcrm_user:your_password@localhost/taxcrm', pool_size=10)
```


### 5. Initialize Application
```bash
# Run web2py (password will be prompted for admin interface)
python web2py.py -a 'your_admin_password' -i 0.0.0.0 -p 8000
```

🖥️ Production Deployment
#### MySQL Configuration
```bash
# In your my.cnf
[mysqld]
innodb_file_per_table=ON
innodb_buffer_pool_size=1G  # Adjust based on RAM
```

#### web2py Startup Script
##### Create /etc/systemd/system/web2py.service:
```bash
[Unit]
Description=web2py production server
After=network.target mysql.service

[Service]
ExecStart=/usr/bin/python /var/www/TaxCRM/web2py.py -a 'your_admin_password' -i 0.0.0.0 -p 80
WorkingDirectory=/var/www/TaxCRM
User=www-data
Restart=always
```

### NGINX Configuration
```bash
server {
    listen 80;
    server_name taxcrm.example.com;
    
    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
    }
}
```bash

🔧 Troubleshooting
<html>
<body>
<!--StartFragment-->
Issue | Solution
-- | --
MySQL connection errors | Verify credentials in db.py and check MySQL user privileges
web2py admin inaccessible | Ensure correct IP/port binding (-i 0.0.0.0 -p 8000)
Database timeout | Increase pool_size in DAL connection string

<!--EndFragment-->
</body>
</html>

📌 Next Steps
Set up SSL certificates (Let's Encrypt)

Configure automated backups for MySQL

Enable web2py scheduler for periodic tasks

Note: For detailed web2py documentation, visit [web2py.com](http://web2py.com/)