- Set up username

export GH_USERNAME=ZakariaAourir

- Set up token

export GH_TOKEN=

- build the docker image

docker build -t flask-app .

- run the app
- 
docker run flask-app

- Login to docker from github to build the image
- 
echo $GH_TOKEN | docker login ghcr.io -u $GH_USERNAME --password-stdin

- tag the docker container
- 
docker tag flask-app:latest ghcr.io/zakariaaourir/flask-app:1.0.0

- push the image to create a package
- 
docker push ghcr.io/zakariaaourir/flask-app:1.0.0
