# 1. download nodejs
https://nodejs.org/dist/v16.14.0/node-v16.14.0-linux-x64.tar.xz

# 2. upload file to server, extract file
~~~bash
tar xvf node-v16.14.0-linux-x64.tar.xz
mv node-v16.14.0-linux-x64 /opt
~~~

# 3. Set the system environment variable for Node.js
~~~bash
$ vi /etc/profile.d/nodejs.sh

#!/bin/sh
export PATH=/opt/node-v16.14.0-linux-x64/bin:$PATH
~~~

# 4. Restart your terminal or access session to make the environment variable effective.
~~~bash
source /etc/profile.d/nodejs.sh
~~~

# 5. Verify the installation with the following commands
~~~bash
$ node -v
$ npm -v
~~~

# 6. download centos-7-sclab-presto-connector.tar
https://github.com/sclab-io/sclab-presto-connector/releases/tag/sclab-presto-connector-0.0.1

# 7. upload and extarct-file
~~~bash
tar xvf centos-7-sclab-presto-connector.tar
~~~

# 8. create .env.production.local
~~~bash
$ cd sclab-presto-connector
$ vi .env.production.local

# Presto/Trino Connection
PRESTO_HOST=172.17.0.1
PRESTO_PORT=8080
PRESTO_USER=sclab-trino-client

# BASIC AUTH
PRESTO_AUTH=BASIC
PRESTO_BASIC_USER=user
#PRESTO_BASIC_PASSWORD=password

# CUSTOM AUTH
#PRESTO_AUTH=CUSTOM
#PRESTO_CUSTOM_AUTH=Sets HTTP Authorization header with the provided string.

# SCLAB IoT (Remove this environment if you do not need to use MQTT)
MQTT_TOPIC=yourtopic/
MQTT_HOST=yourhost
MQTT_CLIENT_ID=your-client-id/1
MQTT_ID=your-id
MQTT_PASSWORD=your-password

# QUERY_#=mqtt;query;topic;interval ms
# QUERY_#=api;query;endPoint
QUERY_1=api;SELECT ROUND( RAND() * 100 ) AS value, NOW() AS datetime;/api/1
QUERY_2=api;SELECT ROUND( RAND() * 1000 ) AS value, NOW() AS datetime;/api/2
# QUERY_3=mqtt;SELECT ROUND( RAND() * 100 ) AS value, NOW() AS datetime;test0;1000
# QUERY_4=mqtt;SELECT ROUND( RAND() * 1000 ) AS value, NOW() AS datetime;test1;5000

# PORT
PORT=3000

# TOKEN
SECRET_KEY=secretKey
JWT_PRIVATE_KEY_PATH=./jwt/jwtRS256.key
JWT_PUBLIC_KEY_PATH=./jwt/jwtRS256.key.pub

# LOG
LOG_FORMAT=combined
LOG_DIR=../logs

# CORS
ORIGIN=your.domain.com
CREDENTIALS=true
~~~

# 9. create JWT key file for API
~~~bash
$ mkdir jwt
$ ssh-keygen -t rsa -b 4096 -m PEM -f ./jwt/jwtRS256.key
# empty passphrase - just press enter
$ openssl rsa -in ./jwt/jwtRS256.key -pubout -outform PEM -out ./jwt/jwtRS256.key.pub
~~~

# 10. Start
~~~bash
./node_modules/.bin/pm2 start ecosystem.config.js --only prod
~~~

# 11. Stop
~~~bash
./node_modules/.bin/pm2 stop 0
~~~

# 12. logs
~~~bash
./node_modules/.bin/pm2 logs
~~~


