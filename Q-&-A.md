### Docker timeout error Windows

If you're trying to pull the container in Windows and get a timeout error, restart Docker.  Error response from daemon: Get https://registry-1.docker.io/v2/: net/http: request canceled while waiting for connection (Client.Timeout exceeded while awaiting headers) https://forums.docker.com/t/error-response-from-daemon-get-https-registry-1-docker-io-v2/23741/12

### Docker port conflict

I had a port conflict between hbase in the docker image and Sophos antivirus on my Mac, but seemed to be able to resolve it by mapping hbase to a different local port. Hopefully that doesn't create problems down the line, but it seems to work for now. Mentioning in case anybody else has a port conflict error when running docker-compose up.

### ssh into Docker

How do I ssh into the Docker container once it's running?  `ssh 127.0.0.1:8022` gives me a "Could not resolve hostname" error, as does port 22, as does `ssh docker.w261:8022`  I applied the hostname mapping per the w261-environment repo.
> I got to a bash shell with this. https://stackoverflow.com/questions/30172605/how-do-i-get-into-a-docker-container . It looks like the ssh daemon isn't enabled by default

### b'Drive has not been shared'

In case anyone encounters this error while setting up docker environment: "ERROR: for w261-environment_quickstart.cloudera_1  Cannot create container for service quickstart.cloudera: b'Drive has not been shared'"
> Solution is to go to docker settings -> Shared Drives and check the box against 'C' to enable sharing C drive between local and docker instance.