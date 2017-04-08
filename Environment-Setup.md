This page will briefly describe how to setup a working environment based on OS X.

### Docker
Refer to [docker official documentation](https://docs.docker.com/docker-for-mac/) on how to install it for OS X.
As docker runs on virtual hosts on OS X, it is managed by docker-machine.
```
docker-machine ls
docker-machine start default
eval $(docker-machine env default)
docker-machine ip default
```
The command list above will, respectively, list the machines that are installed under a directory; start a machine with <default> name; set the environment variables on a machine; and retrieves the IP address for the <default> machine.

This project uses a __docker-compose.yml__ file to define the services that can be run together in isolated environments. In our case, we use it for the database. Run
```
docker-compose up
docker  ps
```
to install the image specified in the file and list the containers.
