### install docker in ubuntu server(once create ec2 instance )
~~~
sudo apt-get install docker.io
~~~
### check docker status running or not
~~~
sudo systemctl status docker
~~~
### check docker ps, it's showing permission error (docker ps
permission denied while trying to connect to the Docker daemon socket at unix:///var/run/docker.sock: Get "http://%2Fvar%2Frun%2Fdocker.sock/v1.47/containers/json": dial unix /var/run/docker.sock: connect: permission denied
)
~~~
docker ps
sudo usermod -aG docker pulse
 newgrp docker
docker ps (agian check docker ps )
docker images

~~~




