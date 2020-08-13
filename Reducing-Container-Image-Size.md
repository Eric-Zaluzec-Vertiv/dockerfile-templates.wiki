### Summary ####
The goal of this wiki page is to provide developers with different methods of reducing the overall filesystem size of their application containers. Each section will cover different methods that can be used. Not all the ways to reduce the filesystem size will be covered. Some methods are more practical than others. There is not a single solution that applies to all containers; for reasons like building with a specific architecture or having runtime dependency packages that are needed in the container.   

### Size Reduction Methods ###

#### [ Choosing A Deployment Image ] ####
When developing & testing an application inside a container, it can be easier to start with a full Linux distro as a container (Ubuntu, Debian, Fedora, etc..) since it provides many standard build and development tools. Once the application's development is in a good state; moving away from a full Linux distro and to a minimal Linux system is recommended. Dockerhub provides Alpine Linux (5MB) images. Also using a SCRATCH(empty) image can be used if your application makes use of statically linked binaries. Statically linked binaries is covered in the next section. 

#### [ Statically Link Binaries ] ####
Applications developed with compiled languages allow you to create binaries with statically linked libraries, meaning all the libraries and functions needed by the application are stored within the compiled executable binary. Using statically link binaries allow containers to get rid of any runtime dependency packages that were built. Typically runtime dependency packages come with several additional packages that require the runtime to correctly funciton, which can bloat the container size.

#### [ Scratch Image ] ####    
Images used for building an application container will have binaries, dev tools, source code, and a base layer which is large in size. Statically link binaries can be copied into a scratch image which is empty. The only function of a scratch image is to execute a single binary. In a scratch container, there is no troubleshooting, bash, or other basic Linux filesystem tools. The image size is the size of the binary.

##### [ Multi Stage Builds ] #####
A multi-stage Docker build makes use of statically link binaries and scratch images. A multi-stage build involves multiple container images where one stage will use one container image to build an application. Another stage will use a scratch or small alpine image to serve as the deployment image. Files can be copied from one stage to another. [Dockerfile multi-stage example](https://github.com/Eric-Zaluzec-Vertiv/dockerfile-templates/blob/test2/examples/multi-stage/Dockerfile).

#### [ Squash A Build ] ####
Some Docker builds will have intermediate layers, especially when there are multiple run instructions used for the build. Running a docker build with option `--squash` will export and save the container image in a single layer to reduce the size. In some versions of docker, the squash option is experimental so the experimental flag has to be set in the docker engine first.

```
sudo vi /etc/docker/daemon.json
{
"experimental": true
}

systemctl restart docker
```

#### [ Package Managers ] ####
When a container image is using a Linux distro that has a package manager, using the package manager to clean up cache and build packages can reduce the filesystem size. Below are a few examples:

- Alpine
```
RUN apk --no-cache --virtual .build-deps add git build-base \
RUN apk del .build-deps
```

- Fedora
```
RUN dnf install -y nginx
RUN dnf clean all
RUN rm -rf /var/cache/yum
```
- Ubuntu
```
RUN apt-get --no-install-recommends install -y build-essential \
	&& apt-get purge -y --auto-remove build-essential \
	&& apt-get remove -y --auto-remove build-essential \
	&& apt-get autoremove --yes \
	&& apt-get clean \
	&& apt-get clean autoclean \
	&& rm -rf /var/lib/apt/lists/* \ 
	&& rm -rf /var/cache/apt \
	&& rm -rf /var/lib/{apt,dpkg,cache,log}/ 
```

#### [ Build Dependencies ] ####
Any packages that are build in the deployed containers should clean up all build dependencies & development tools. The examples in the section above show best practices for this.

#### [ Manual File Removal ] ####
Manual removing of files in a container is tedious but effective, however it should not be the first method used to slim down a contianer filesystem size. If an application is not a compiled statically linked binary; then the filesystem may include some runtime dependency packages. Most of the time these packages can come with files and directories that are not needed for deployment. In the Dockerfile used to build the container, a developer can manually write instructions to delete files and directories but will have to know the directory path and specify it in the Dockerfile. From within a development container, running a `du -m --max-depth=1` and `ls -al -S` command can narrow down files and directories that are large on your filesystem. Files identified as not needed can be removed. Some package managers, like apt on Ubuntu, won't allow you to delete some packages without deleting other packages that require them; which is why this manual file removal method is here. Removing some essential packages during a docker build can break the build while manually removing not needed essential package files wlil not break the build.   

An example can be how the python3 tornado module has a 3MB sized test directory and the python3 module asyncpg has a protocol.c source code file that is 4MB in size; both are not used for deployment. They can be removed `RUN rm -Rf /usr/local/lib/python3.7/dist-packages/asyncpg/protocol/protocol.c /usr/local/lib/python3.7/dist-packages/tornado/test`.

 
#### [ Export/Import ] ####
In the case where files were manually removed in a container during a docker build or a package manager was used to clean up a large amount of packages & cache; the container image size shown in docker may be larger than the actual container filesystem size when it is running. To resize the container image, a docker format command could help reduce the size but it has been found that running a docker export on a created container, then importing that container back into docker will resize the image to the correct filesystem size.