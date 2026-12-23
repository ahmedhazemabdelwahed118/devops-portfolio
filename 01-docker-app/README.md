# Project 1: Containerize a small web app

Goal: run a small web app in Docker with a small, secure image.

## Note
 
Replace these env {$} values with your own names or commands will fail 

Ex : docker build -t my-image .
 
## Run it

docker build -t $image-name .  #Build the image from docker file

docker run -d --name $ cont-name -p $port-number $image-name #run the container

## Check it the container work 

docker ps # check if container is up and running

curl localhost:$port-number/health # Test the endpoint


## A problem I solved

The container exited straight away with code 0 and empty logs.
I compared the file with what the app needed and found that the line
that starts the server was missing. I added it, rebuilt the image and
tested it again.
