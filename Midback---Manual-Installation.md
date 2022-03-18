 Tested On Ubuntu LTS 18.04

# Step 1: Database

In this wiki I will use postgresql-10 as a demo, but it works with other versions
```
apt install postgresql-10
```
When installed, enter the path: **/etc/postgresql/10/main/**
and edit the file: **postgresql.conf**
```
cd /etc/postgresql/10/main/
vim postgresql.conf
```
Change the following line
```
listen_addresses = 'localhost' 
To 
listen_addresses = '*'
```

Edit the file: **pg_hba** and add line:
```
host  	all  		all 		all 			md5
```
This will make postgresql listen for external connections.

Start the postgresql service
```
systemctl enable postgresql
```
Set a password to access the database
```
sudo -i -u postgres psql -c "ALTER USER postgres PASSWORD 'database-password';"
```
Create a database named Midback
```
sudo -i -u postgres createdb Midback
```
Enable port 5432 on your firewall
```
ufw allow from any to any port 5432 proto tcp
```
If you don't have **ufw** installed, just install it with the following command
```
apt install ufw
```
finally restart postgresql and see if port 5432 is open
```
systemctl restart postgresql
ss -nlt
```
If everything works, the following ports will open
```
LISTEN         0               128                                [::]:5432                           [::]:*
```

# Step 2: Node.js Server

In this wiki I will use nodejs 16.x as a demo, but it works with other versions
```
apt install nodejs
```

Clone the Midback Repositories
```
git clone https://github.com/Dyoniso/Midback
```
If you don't have **git** installed, just install it with the following command
```
apt install git
```
Enter the newly cloned repository folder and install the project modules
```
cd Midback
npm install
```
When all modules are installed, create an **env** file in the repository folder
```
vim .env
```
with the following contents
```
SERVER_PORT=5000
HOSTNAME=127.0.0.1
DATABASE_URL=postgres://postgres:database-password@127.0.0.1:5432/Midback
MB_MAX_FILES=8000
MB_PAGE_SIZE=80
MB_ADS_KEY=1753969
MB_FILES_ACCESS_URL=/files
MB_ADMIN_PASSWORD=X_ADMIN_PASSWORD
MB_HOLIDAYS_RANGE=8
MB_HOLIDAYS_CYCLE=true
MB_GOAL_CYCLE=true
MB_VIP_CYCLE=true
MB_SAME_FILES=false
MB_PASSPORT=true
MB_PUBLIC_POST=true
```
This will be the Midback configuration file, if you want to change the amount of files per page, disable or enable specific systems, change the administrator password or connect to other database types, use this file to configure.

Inside the repository create a folder called **security**
```
mkdir security
```
Now inside the **security** folder generate the set of keys RS256
```
ssh-keygen -t rsa -b 4096 -m PEM -f jwtRS256.key
# Don't add passphrase
openssl rsa -in jwtRS256.key -pubout -outform PEM -out jwtRS256.key.pub
```
Install ffmpeg
```
apt install ffmpeg
```
The ffmpeg will be responsible for creating thumbnails of videos for demo

Test node server
```
node app.js
```
If all is well, the node's server will start without errors on port 5000 and create all the tables and columns necessary for Midback to work.

# Step 3: Nginx Proxy

Install nginx
```
apt install nginx
```
Copy the Midback repository to **/var/www/midback**
```
cp Midback /var/www/midback
```
Enter the **/etc/nginx/sites-available** path and edit **default** file
```
cd /etc/nginx/sites-available/
vim default
```
Put the following content
```
#Nginx Config
server {
  client_max_body_size 20M;
  listen 80;

  root /var/www/midback/public;
  index index.html index.htm;
  server_name midback;

  location / {
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header Host $http_host;
    proxy_set_header X-NginX-Proxy true;

    proxy_pass    http://127.0.0.1:5000;
  }
}
```
Copy the **default** file to the following path: **/etc/nginx/sites-enabled**
```
cp default /etc/nginx/sites-enabled/default
```
Enable port 80 on your firewall
```
ufw allow 80
```
Test nginx configuration
```
nginx -t
```
If everything works, the following message will appear
```
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```
restart nginx service
```
systemctl restart nginx
```
See if port 80 is open
```
ss -nlt
```
If everything works, the following ports will open
```
LISTEN         0               128                             0.0.0.0:80                          0.0.0.0:*
```

# Step 4: Up Midback Service:

Enter the path: **/etc/systemd/system/** and create a file: **midback.service**
```
cd /etc/systemd/system/
vim midback.service
```
Put the following content
```
[Unit]
Description="Midback Service"

[Service]
ExecStart=/usr/bin/node app.js
WorkingDirectory=/var/www/midback/
Restart=always
RestartSec=600
StandardOutput=syslog
StandardError=syslog
SyslogIdentifier=Midback

[Install]
WantedBy=multi-user.target
```
Save the file and start the service
```
systemctl enable midback.service
systemctl start midback.service
```
Test the service
```
systemctl status midback.service
```
If everything works, the following message will appear
```
● midback.service - "Midback Service"
   Loaded: loaded (/etc/systemd/system/midback.service; enabled; vendor preset: enabled)
   Active: active (running) since Wed 2021-12-29 15:14:03 UTC; 39min ago
 Main PID: 993 (node)
    Tasks: 10 (limit: 1903)
   CGroup: /system.slice/midback.service
           └─993 /usr/bin/node app.js
```

We're at the end, if everything is working without errors, access Midback via the remote server's ip on port 80




















