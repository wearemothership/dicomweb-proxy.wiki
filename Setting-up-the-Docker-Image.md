This guide explains how to set up the docker image on a network that uses a DICOM DIMSE Server setup. For the guide it is assumed that docker is set up on the server.

1. Create required volumes:

        `docker volume create logs` 
        `docker volume create data` 
        `docker volume create certs` 
        `docker volume create config` 

2. Create certificates on the main Certificate Authority and copy them into the certs volume. This is usually located in:

        `/etc/lib/docker/volumes/certs/_data`

3. Take config/default.json from the dicomweb-proxy project and copy it into the config volume, renaming it `production.json`: 

        `/etc/lib/docker/volumes/config/_data`

4. Open the production.json file and edit as follows:
        a) Edit the 'peers' value to contain the correct values for the DICOM DIMSE Server on the network. If it is the same machine, the IP can stay the same. Check the port is correct and set the AET to something meaningful for the server.  
        b) Check the transferSyntax used (default for vPop is JPEG Baseline: 1.2.840.10008.1.2.4.50 to save on data transfer)  
        c) Ensure verboseLogging is false  
        d) Set the websocketUrl to point to the vPop Websocket Server  
        e) Set the websocketToken to be the value generated for the token and added to the vPop Database - these must be identical as this forms part of the token security and it will fail if they're not the same.  
        f) Set up all three of the certificate paths. The certs volume is mounted relative to the current directory so it should be something like:  
  
            `./certs/certificate.pem`  
          
        NOTE: The vPop PACS server is set to secure mode, so dicomweb-proxy will reject the connection without secure mode and correct certificates.

5. Pull down the docker image for dicomweb-proxy:

        `docker image pull registry.digitalocean.com/vpop-pacs/dicomwebproxy:latest`

6. Start the docker image:

        `docker run -d \`
              `--mount type=volume,src=logs,dst=/usr/src/dicomweb-proxy/logs \`
              `--mount type=volume,src=data,dst=/usr/src/dicomweb-proxy/data \`
              `--mount type=volume,src=certificates,dst=/usr/src/dicomweb-proxy/certs,readonly \`
              `--mount type=volume,src=config,dst=/usr/src/dicomweb-proxy/config,readonly \`
              `--name dicomwebproxy \`
              `--network host \`
              `registry.digitalocean.com/vpop-pacs/dicomwebproxy`

7. Check the container is running: `docker container ls` (if it's not running it won't show up, if you use `docker container ls -a` it will show non-running containers).

8. Check the docker logs for errors: `docker logs dicomwebproxy`

9. Start Watchtower:

        `docker run -d \`
              `--name watchtower \`
              `-v /root/.docker/config.json:/config.json \`
              `-v /var/run/docker.sock:/var/run/docker.sock \`
              `containrrr/watchtower dicomwebproxy -i 1800`

    NOTE: This setup checks for a new version of dicomwebproxy every 30 mins (1800 seconds), this value can be set to anything sensible depending on the situation.