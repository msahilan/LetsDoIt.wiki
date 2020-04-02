Docker Commands 

// Build docker 
Docker build -t name .

//List All Images 
Docker images

// List running container 
Docker ps 

// List All Container 
Docker ps -a

// Start at Detach Mode 
docker run --publish 8000:8080 --detach --name letsdoit letsdoit
docker run -p 8000:8080 -d --name letsdoit letsdoi 

//  Check logs 
Docker logs <container-name>

// gets into container 
docker exec -it <container-name> bash   

// Remove Container 
docker rm <container-name>

// Remove Images  docker rmi <image-name>
