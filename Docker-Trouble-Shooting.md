###Trouble Shooting
1. If you see `Couldn't connect to Docker daemon`
    1. Try `docker-machine start default`
    1. Run `eval "$(docker-machine env default)`
1. If you see `Cannot start service [your_service]: driver failed programming external connectivity on endpoint [your_container]` or `Bind for 0.0.0.0:8000 failed`
    1. Make sure you run `docker-compose down` on all other containers that could still be open
1. To update your `node_modules` and/or `bower_components` folder in docker
    1. Run `docker-compose up --build`
        - This will only work if the bower.json or package.json has changed. Docker will see the change and update the packages
        - Note: sometimes this doesn't work, so you may have to move on to later steps
    1. First try to start the yourrepo_node container 
        1. Open the Docker Quick Start Terminal 
        1. Navigate to where this code is located on your computer
        1. Start yourrepo_node by running `docker-compose up`
    1. If the container doesn't exit (i.e. if the terminal just stops and doesn't let you type)
        1. Open a new Docker Quickstart Terminal
        1. Connect to the running container `docker exec -it yourrepo_node bash`
        1. Run `npm install` and/or `bower install --allow-root`
    1. If the docker container doesn't keep running
        1. Delete the volume holding your node_modules 
            1. Run `docker volume rm [volume_name]` e.g. `docker volume rm yourrepo_node_modules`
            1. Note: to find your volume name, list all volumes on your machine with the `docker volume ls`
            1. Note: if you get this error `Unable to remove volume, volume still in use:` you may need to run `docker-compose down`
        1. Delete the volume holding your bower_components
            1. See instructions to delete volume for node_modules, just change the [volume name]
        1. Run `docker-compose up --build`
1. To see what is inside a running container
    - run `docker exec -it [container_name] bash` (e.g.  `docker exec -it yourrepo_node bash`)
1. To see what is inside a built docker image
    - run `docker run -t -i [image_name] bash` (e.g.  `docker run -t -i yourrepo_node bash`)