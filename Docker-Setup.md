### install docker in ubuntu server(once create ec2 instance )
~~~
sudo apt-get install docker.io
~~~
### check docker status running or not
~~~
sudo systemctl status docker
~~~
# Command to Build with Timestamp:
~~~
docker build -t shoppre-cms:$(date +%Y%m%d%H%M%S) .
~~~
# Run Docker Image on Port 2027
~~~
docker run -d -e PORT=2027 -p 2027:2027 shoppre-cms:20250708110558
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

##  Blue-Green Deployment Steps (Deploy with Zero Downtime)
### STEP 1: Your current container is live (Blue)
~~~
docker run -d -p 2027:2027 --name seo-blog-blue my-seo-blog
~~~
### NGINX config:
~~~
location / {
    proxy_pass http://localhost:2027;
}
~~~

### STEP 2: Build and run new version on a different port (Green)(Test this version on http://your-ip:2028)
~~~
docker build -t my-seo-blog .
docker run -d -p 2028:2027 --name seo-blog-green my-seo-blog
~~~
### STEP 3: Switch NGINX to Green version
## Edit your NGINX config (e.g. /etc/nginx/conf.d/blog.conf):
~~~
location / {
    proxy_pass http://localhost:2028;
}
~~~
### Then reload NGINX:
~~~
sudo nginx -t
sudo systemctl reload nginx
~~~
### STEP 4: Stop and remove old version (Blue)
~~~
docker stop seo-blog-blue
docker rm seo-blog-blue
~~~
### 🔄 Rollback? Easy!(option)
~~~
# Stop the green version
docker stop seo-blog-green
docker rm seo-blog-green

# Start the blue again
docker run -d -p 2027:2027 --name seo-blog-blue my-seo-blog

# Update NGINX to point back to 2027 and reload it
~~~
###  Summary

Run Blue - docker run -p 2027:2027

Run Green - docker run -p 2028:2027

NGINX Switch - Update proxy to 2028

Rollback Easy - Revert proxy, restart Blue












