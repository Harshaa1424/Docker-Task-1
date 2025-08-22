   ,     #_
   ~\_  ####_        Amazon Linux 2023
  ~~  \_#####\
  ~~     \###|
  ~~       \#/ ___   https://aws.amazon.com/linux/amazon-linux-2023
   ~~       V~' '->
    ~~~         /
      ~~._.   _/
         _/ _/
       _/m/'
Last login: Fri Aug 22 15:14:55 2025 from 13.233.177.3
[ec2-user@ip-172-31-45-247 ~]$ ^[[200~sudo docker ps -a
-bash: $'\E[200~sudo': command not found
[ec2-user@ip-172-31-45-247 ~]$ sudo docker ps -a
CONTAINER ID   IMAGE     COMMAND                  CREATED         STATUS         PORTS                                   NAMES
37db8067b3b7   nginx     "/docker-entrypoint.…"   6 minutes ago   Up 6 minutes   80/tcp                                  app2
a462a514da4a   nginx     "/docker-entrypoint.…"   6 minutes ago   Up 6 minutes   80/tcp                                  app1
3fa848fe0e7a   nginx     "/docker-entrypoint.…"   7 minutes ago   Up 7 minutes   0.0.0.0:8081->80/tcp, :::8081->80/tcp   web1
[ec2-user@ip-172-31-45-247 ~]$ sudo docker exec -it app1 curl http://app2
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto;
font-family: Tahoma, Verdana, Arial, sans-serif; }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, the nginx web server is successfully installed and
working. Further configuration is required.</p>

<p>For online documentation and support please refer to
<a href="http://nginx.org/">nginx.org</a>.<br/>
Commercial support is available at
<a href="http://nginx.com/">nginx.com</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>
[ec2-user@ip-172-31-45-247 ~]$ sudo docker network ls
NETWORK ID     NAME      DRIVER    SCOPE
2e44bba20888   bridge    bridge    local
7bbe814dec3c   host      host      local
a04b58f9a25b   mynet     bridge    local
eadf389a6b62   none      null      local
[ec2-user@ip-172-31-45-247 ~]$ sudo docker run -d --network=mynet --name app1 nginx
sudo docker run -d --network=mynet --name app2 nginx
docker: Error response from daemon: Conflict. The container name "/app1" is already in use by container "a462a514da4a2f3b55e6092cb41964859fcf572211643a20911111d81c65cafe". You have to remove (or rename) that container to be able to reuse that name.
See 'docker run --help'.
docker: Error response from daemon: Conflict. The container name "/app2" is already in use by container "37db8067b3b7596c58f768563dbe8cac450b4772a3406241eb395c5a7e088fbb". You have to remove (or rename) that container to be able to reuse that name.
See 'docker run --help'.
[ec2-user@ip-172-31-45-247 ~]$ sudo docker ps -a
CONTAINER ID   IMAGE     COMMAND                  CREATED          STATUS          PORTS                                   NAMES
37db8067b3b7   nginx     "/docker-entrypoint.…"   36 minutes ago   Up 36 minutes   80/tcp                                  app2
a462a514da4a   nginx     "/docker-entrypoint.…"   36 minutes ago   Up 36 minutes   80/tcp                                  app1
3fa848fe0e7a   nginx     "/docker-entrypoint.…"   37 minutes ago   Up 37 minutes   0.0.0.0:8081->80/tcp, :::8081->80/tcp   web1
[ec2-user@ip-172-31-45-247 ~]$ sudo docker rm app2
Error response from daemon: cannot remove container "/app2": container is running: stop the container before removing or force remove
[ec2-user@ip-172-31-45-247 ~]$ sudo docker run -d --network=mynet --name app2_new nginx
4cac74352fd8df7c4b5151a584a19806edeae5788fea177633331dbe44d7e665
[ec2-user@ip-172-31-45-247 ~]$ sudo docker run -d --network=mynet --name app1 nginx
sudo docker run -d --network=mynet --name app2 nginx
sudo docker exec -it app1 curl http://app2
docker: Error response from daemon: Conflict. The container name "/app1" is already in use by container "a462a514da4a2f3b55e6092cb41964859fcf572211643a20911111d81c65cafe". You have to remove (or rename) that container to be able to reuse that name.
See 'docker run --help'.
docker: Error response from daemon: Conflict. The container name "/app2" is already in use by container "37db8067b3b7596c58f768563dbe8cac450b4772a3406241eb395c5a7e088fbb". You have to remove (or rename) that container to be able to reuse that name.
See 'docker run --help'.
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto;
font-family: Tahoma, Verdana, Arial, sans-serif; }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, the nginx web server is successfully installed and
working. Further configuration is required.</p>

<p>For online documentation and support please refer to
<a href="http://nginx.org/">nginx.org</a>.<br/>
Commercial support is available at
<a href="http://nginx.com/">nginx.com</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>
[ec2-user@ip-172-31-45-247 ~]$ sudo docker rm -f app1 app2
app1
app2
[ec2-user@ip-172-31-45-247 ~]$ sudo docker run -d --network=mynet --name app1 nginx
sudo docker run -d --network=mynet --name app2 nginx
61773fb3732818df352d204610a563c2c1f7bd6e32231d0b6393975cffdf8f9c
c284f1be080a4dcdedc2951963fcc62fd83391ebd2068ac5c900514c51e809d6
[ec2-user@ip-172-31-45-247 ~]$ sudo docker ps
CONTAINER ID   IMAGE     COMMAND                  CREATED              STATUS              PORTS                                   NAMES
c284f1be080a   nginx     "/docker-entrypoint.…"   17 seconds ago       Up 16 seconds       80/tcp                                  app2
61773fb37328   nginx     "/docker-entrypoint.…"   18 seconds ago       Up 17 seconds       80/tcp                                  app1
4cac74352fd8   nginx     "/docker-entrypoint.…"   About a minute ago   Up About a minute   80/tcp                                  app2_new
3fa848fe0e7a   nginx     "/docker-entrypoint.…"   42 minutes ago       Up 42 minutes       0.0.0.0:8081->80/tcp, :::8081->80/tcp   web1
[ec2-user@ip-172-31-45-247 ~]$ sudo docker exec -it app1 curl http://app2
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto;
font-family: Tahoma, Verdana, Arial, sans-serif; }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, the nginx web server is successfully installed and
working. Further configuration is required.</p>

<p>For online documentation and support please refer to
<a href="http://nginx.org/">nginx.org</a>.<br/>
Commercial support is available at
<a href="http://nginx.com/">nginx.com</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>
[ec2-user@ip-172-31-45-247 ~]$ sudo docker images
REPOSITORY   TAG       IMAGE ID       CREATED      SIZE
nginx        latest    ad5708199ec7   9 days ago   192MB
[ec2-user@ip-172-31-45-247 ~]$ sudo docker volume ls
DRIVER    VOLUME NAME
local     mydata
[ec2-user@ip-172-31-45-247 ~]$ sudo docker run -d --name testvol -v mydata:/usr/share/nginx/html nginx
a7d5e5d9c1a978c1fc917355f5608dcf8245c138e7633e87991d28e04d89dde6
