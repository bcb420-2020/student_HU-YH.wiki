# Objective

Practice and learn docker

# Note

## Get docker run properly on **Windows**

Remeber to check hyper-v and virtualization on motherboard setting.

Seems Oracle Virtualbox can also be used to make docker run, but confused about the mechanism.

On windows, docker are running windows container by default, since most docker image are built based on linux, remeber to switch linux container. There is an option for this kind of switching on docker desktop main menu

## Map working directory to docker on **Windows**

docker run -v "$(pwd)":/home/bioc/rstudio/projects -e PASSWORD=password -p 8787:8787 --add-host "localhost:###.###.###.###" risserlin/em_base_image:em_testing

change "$(pwd)" to local directory absolute path, absolute path means the path starts with **/**(not \)

Be careful, was spending a lot of time search for how to map working directory and did not notice the result are not for windows.

[Learnt from stackoverflow](https://stackoverflow.com/questions/35767929/using-docker-via-windows-console-includes-invalid-characters-pwd-for-a-local-v)

Or alternatively, kitmatic can be used to create a new local folder for sharing files with container.