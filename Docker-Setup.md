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



# GitHub Actions Workflow (.github/workflows/deploy.yml):
~~~
name: Build & Deploy

on:
  push:
    branches:
      - main

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Login to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      - name: Build and Push Image
        uses: docker/build-push-action@v5
        with:
          context: .
          file: ./Dockerfile
          push: true
          tags: haleshrb/test:latest

      - name: SSH & Deploy to Server
        uses: appleboy/ssh-action@v1.0.0
        with:
          host: ${{ secrets.DEPLOY_SERVER }}
          username: ${{ secrets.DEPLOY_USER }}
          key: ${{ secrets.DEPLOY_SSH_KEY }}
          script: |
            docker pull haleshrb/test:latest
            docker stop shopprecms-container-v2 || true
            docker rm shopprecms-container-v2 || true
            docker run -d --name shopprecms-container-v2 -p 2027:2027 haleshrb/test:latest
~~~
## Add SSH Key Secrets to your GitHub repo:
~~~
DEPLOY_SERVER: 194.195.112.247 (server IP)

DEPLOY_USER: pulse (server user name)

DEPLOY_SSH_KEY: your private SSH key contents (never add password-based login)

### GitHub Repo → Settings → Secrets and variables → Actions → New repository secret

~~~

DOCKER_USERNAME | Your Docker Hub username
DOCKER_PASSWORD | Your Docker Hub password
DEPLOY_SERVER | 194.195.112.247
DEPLOY_USER | pulse
DEPLOY_SSH_KEY | Contents of your private key


~~~
### How to add DEPLOY_SSH_KEY in git 
## Navigate to:
~~~
Settings → Secrets and variables → Actions → New repository secret
~~~
## In the Name field, enter:
~~~
DEPLOY_SSH_KEY
~~~
## In the Secret field, paste the full private key content (id_rsa).

## Click Add secret.

## Private Key Formatting
### GitHub secrets sometimes corrupt multiline strings. Make sure the private key in DEPLOY_SSH_KEY:
~~~
Starts with -----BEGIN OPENSSH PRIVATE KEY-----

Ends with -----END OPENSSH PRIVATE KEY-----
~~~
### Was added by pasting as a secret, not uploading a file

### Also, confirm that the public key is in your server's ~/.ssh/authorized_keys under the pulse user:

 ~~~
cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
~~~
### id_rsa_deploy ← PRIVATE KEY (put this in GitHub Secret)

id_rsa_deploy.pub ← PUBLIC KEY (put this in server)







# reate a Docker Hub account and set it up for deployment with GitHub Actions
## Create a Docker Hub Account
1.Go to: https://hub.docker.com
2. Click Sign Up
3. Fill details:
. Username (unique)
. Email
. Password
4. Verify your email
5. Login to Docker Hub
6. Done — your Docker Hub account is ready.





