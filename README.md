 <!-- How to run -->

conda create -n test python=3.11 -y

conda activate test

pip install -r requirements.txt



<!-- Docker Test -->
docker pull hello-world

docker run hello-world



```bash
docker ps
docker ps -a
docker rm $(docker p -a -q)
docker images -a
docker rmi <imagename>
docker rmi $(docker images -q)



## docker custom image
docker build -t paulajibola/app:latest .
docker run -p 8080:8080 paulajibola/app:latest
docker run -d -p 8080:8080 paulajibola/app:latest


## Push to Docker Hub:
1. docker login
2. docker push paulajibola/app:latest

