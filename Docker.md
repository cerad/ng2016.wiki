Still not sure exactly what Docker does but it seems pretty popular.  Docker for Windows was released fairly recently.  Downloaded and ran the msi file. It set this Hyper-V stuff and rebooted.  Took a long time to reboot but that may have been because of upgrades.

Tried to start existing vmware instance and got something about Credential Guard failure. 
https://kb.vmware.com/selfservice/microsites/search.do?language=en_US&cmd=displayKC&externalId=2146361
Looks like Hyper-V needs to be turned off.
Investigate later.  Kind of sad.  Maybe try the toolbox.

    docker run hello-world
    Loaded an image and generated a Hello from Docker message.
    docker images # Shows the hello-world image
    docker ps # still empty, lists containers
    docker info
    docker version

    docker run -it ubuntu bash

Gave me a bash shell as expected.  Tried lsb_release to see the version but no luck.  Worked okay otherwise.  
Made a directory and a file but after existing an restating it went away.  I guess it all resets.  Not unexpected.

    docker run -d -p 80:80 --name webserver nginx # difference between run and start?
    docker ps # Shows the running container
    docker stop webserver
    docker start webserver # How to know this name from image?

localhost worked as expected.

    # Did not work, tried to run windows /bin/echo?
    docker run ubuntu /bin/echo "Hello There"
    docker run ubuntu ls -l bin/echo # Worked
    docker run ubuntu bin/echo "Hello there" # Works without forward slash

The forward slash works in power shell.  Go figure.  
Using powershell does get rid of the color problem but need to use php bin/console

run an image, keep track of the id, exit then 
    docker run -it ubuntu # latest at 16.04
    docker start -i 1c39eb60dbb1
to restart with your changed
    apt-get update
    apt-get install php # Currently at 7.0

    docker commit 1c39eb60dbb1 cerad/php7:v2



