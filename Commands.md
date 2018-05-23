### FROM <image>[:<tag>] [AS <name>]
* Defines the image
* Every dockerfile must start with FROM

### WORKDIR /path/to/workdir
* Specifies the path every RUN, CMD, ENTRYPOINT, COPY, ADD is executed

### RUN <command>
* Executes the command

### CMD ["executable","param1","param2"]
* Makes the container executable with default parameters
* Only one per dockerfile

### EXPOSE <port> [<port>/<protocol>...]
* Specifies the port and protocol (default/none provided: TCP)
* Only documentation purpose, has no effect

### ENV <key> <value>
* Specifies an enviroment variable

### COPY [--chown=<user>:<group>] <src>... <dest>

### USER <user>[:<group>]
* Specifies the user and group for running the commands (RUN, CMD, ...)