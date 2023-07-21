### Running RHESSys on Docker    
A Docker image of RHESSys is now available for download. This facilitates user applications across a wider variety of platforms.    

The Docker Engine (Docker Desktop) itself can run on different operating systems. There are versions of Docker Engine specifically built for major operating systems, such as Windows, macOS, and various Linux distributions.    
The RHESSys Docker image contains the RHESSys code files and a compiled version of RHESSys - so simulations can be run within a Docker container - eliminating the need for users to download and compile RHESSys themselves. The R program is also installed on the RHESSys Docker image, along with the RHESSysIOinR package, so our R tools and R scripts can be used to run RHESSys within R in the RHESSys Docker container.   

* Create a Docker account in order to access Docker Hub repositories and the RHESSys Docker image    
* [Install Docker](https://docs.docker.com/get-docker/) - download Docker Desktop for your operating system (Mac, Windows, Linux)     
* Start the Docker application - Docker desktop    
* Open a shell window
* Pull the RHESSys Docker image from the command line   
docker pull rhessys/rhessys:develop    
* Start a Docker container and establish a link between the docker and the files on your local computer - i.e. bind a local volume to a directory in the container:    
docker run --name YouAssignTheName -v PathAndDirectoryContainingYourFiles:/ProjectNameCreatedInDocker -it rhessys/rhessys:develop    
