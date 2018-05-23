### FROM <image>[:<tag>] [AS <name>]
* Defines the image
* Every dockerfile must start with FROM

### WORKDIR /path/to/workdir
* Specifies the path every RUN, CMD, ENTRYPOINT, COPY, ADD is executed