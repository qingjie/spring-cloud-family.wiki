## **Setup Steps**

`sudo apt-get update`

`sudo apt-get install -y   apt-transport-https     ca-certificates     curl     software-properties-common`

`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`

`add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"`

`sudo apt-get update`

`sudo apt-get install -y docker-ce`

```
curl -L https://github.com/docker/compose/releases/download/1.17.0/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose
```

`sudo chmod +x /usr/local/bin/docker-compose`

`git clone https://github.com/thienngho/PiggyMetrics.git`

`cd PiggyMetrics`

`export CONFIG_SERVICE_PASSWORD=123456`

`export NOTIFICATION_SERVICE_PASSWORD=123456`

`export STATISTICS_SERVICE_PASSWORD=123456`

`export ACCOUNT_SERVICE_PASSWORD=123456`

`export MONGODB_PASSWORD=123456`

`docker-compose up -d`

**Waiting in 5m to ensure all services are up and running.**

**Run `docker-compose ps`**

We will have output like this. State should be **Up** for all containers

```
               Name                              Command               State                                      Ports
-----------------------------------------------------------------------------------------------------------------------------------------------------------
piggymetrics_account-mongodb_1        /init.sh                         Up      27017/tcp
piggymetrics_account-service_1        java -Xmx200m -jar /app/ac ...   Up      6000/tcp
piggymetrics_auth-mongodb_1           /init.sh                         Up      27017/tcp
piggymetrics_auth-service_1           java -Xmx200m -jar /app/au ...   Up      5000/tcp
piggymetrics_config_1                 java -Xmx200m -jar /app/co ...   Up      8888/tcp
piggymetrics_gateway_1                java -Xmx200m -jar /app/ga ...   Up      0.0.0.0:80->4000/tcp
piggymetrics_monitoring_1             java -Xmx200m -jar /app/mo ...   Up      0.0.0.0:9000->8080/tcp, 0.0.0.0:8989->8989/tcp
piggymetrics_notification-mongodb_1   /init.sh                         Up      27017/tcp
piggymetrics_notification-service_1   java -Xmx200m -jar /app/no ...   Up      8000/tcp
piggymetrics_rabbitmq_1               docker-entrypoint.sh rabbi ...   Up      15671/tcp, 0.0.0.0:15672->15672/tcp, 25672/tcp, 4369/tcp, 5671/tcp, 5672/tcp
piggymetrics_registry_1               java -Xmx200m -jar /app/re ...   Up      0.0.0.0:8761->8761/tcp
piggymetrics_statistics-mongodb_1     /init.sh                         Up      27017/tcp
piggymetrics_statistics-service_1     java -Xmx200m -jar /app/st ...   Up      7000/tcp
```

## **Endpoints - Change `IP_SERVER` with public IP of Server. Ensure open these ports to access**

```
http://IP_SERVER:80 - Gateway
http://IP_SERVER:8761 - Eureka Dashboard
http://IP_SERVER:15672 - RabbitMq management (default login/password: guest/guest)
```

```
docker-compose stop
docker-compose rm
```

```
netstat -ap tcp | grep -i "listen"
sudo lsof -PiTCP -sTCP:LISTEN
sudo /usr/sbin/apachectl stop
```