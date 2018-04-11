## Introduction 
Every backend service have a "service" Docker file witch located in root directory of project 
> Ex: https://github.com/Appscrunch/Multy-back/blob/master/Dockerfile


Docker compose file set up all environment for back-end correct work it is located at
> https://github.com/Appscrunch/Multy-back/blob/master/docker-compose.yml

## Set up
```# Multy-back
git clone https://github.com/Appscrunch/Multy-back.git
docker build .
# Fetch your build image id
docker images
docker login
docker tag !imageid! multyio/multy-back:!tag!
docker push multyio/multy-back:!tag!```

# Multy-BTC-node-service
git clone  https://github.com/Appscrunch/Multy-BTC-node-service.git
docker build .
# Fetch your build image id
docker images
docker login
docker tag !imageid! multyio/multy-btc-node-service:!tag!
docker push multyio/multy-back:!tag!


git clone https://github.com/Appscrunch/Multy-back.git
cd $GOPATH/github.com/Appscrunch/Multy-back
docker-compose up




