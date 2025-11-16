Guide explaining how to use VSDS

# Using already created images

The easiest way to create a server using VSDS is using the already created images from **Docker Hub**. Those images were generated using the exact **Dockerfile** and **entrypoint.sh** from the [GitHub repository](https://github.com/XurxoMF/vsds).

Let's see how to create a server using this images:

## 1. Install Docker (If you don't have it yet)

To use a Docker image you need Docker, it's pretty obvious right?

Docker it's extremely easy to install! Go to the Docker website here: [https://www.docker.com/](https://www.docker.com/) and follow the steps to install it for your operating system. On Windows it's a .exe, on Linux it's a command… it's really easy.

If you're using Docker Desktop, the app, you can use the `Terminal` button on the bottom right of the Docker Desktop app to run commands instead of opening a new terminal.

## 2. Create the data folder

Every server needs a folder to store all the data like **worlds, player data, mods, configs…** so create a new folder anywhere you want!

Remember where you've created this folder because you'll need the path to it on the future.

If you want to have multiple servers I recommend you to create a servers folder with another folder for each server with it's data inside. Like `Servers/MyServer`, `Servers/AnotherServer`…

## 3. Create the server

Yes, that's it, everything is ready to create the server! To do this just run the next command depending on your operating system:

### 3.1. Linux

To install and start the server you just need to run the next command changing the part between `<>`, those included, following the next guide:

- `<container_name>` is the name of the container. You can use the name of your server like **MyServer** or whatever.
- `<server_port>` is the port the server will listen to. Default port is **42420** so if you only have 1 server you can use that one.
- `<data_folder>` this is the path to the data folder you created on the “2. Create the data folder” part of this guide. It can be absolute (/home/username/myserverdata) or relative (./myserverdata) depending on the folder you're right now.
- `<server_version>` is the version of the game you want to create the server on. For example: **1.20.12, 1.21.0-rc.1…** You can also use generic tags like this ones:
  - `latest` is the latest version, no matter if it's stable or rc.
  - `stable` is the latest stable version.
  - `rc` is the latest rc version.

Example: <container_name> should be changed to MyServer not <MyServer>. <data_folder> should be changed for /serverdata not </serverdata>.

```sh
docker run -dit --name <container_name> \
  -e UID=$(id -u) -e GID=$(id -g) \
  -p <server_port>:42420 \
  -v <data_folder>:/data \
  --restart unless-stopped \
  --sig-proxy=false \
  xurxomf/vsds:<server_version>
```

> [!WARNING]
> ### ⚠️ DON'T EXECUTE THE DOCKER COMMAND AS ROOT  
> The server will use the local user UID and GID to work properly and running it as root will make it crash and not work properly.  
> If you can't run docker commands, follow the Docker guide to add yourself to the docker group: [https://docs.docker.com/engine/install/linux-postinstall/](https://web.archive.org/web/20250917101154mp_/https://docs.docker.com/engine/install/linux-postinstall/)

> [!NOTE]
> Linux uses the UID and GID to allow read, write, execute permissions on folders. The VSDS containers do not use the root user for security reasons so, if the UID and GID os the local data folder owner(your user) doesn't match the container vintagestory user UID and GID it'll not be able to read, write or execute anything and it'll fail. To fix this, the container changes the UID and GID of the vintagestory user to match the ones of your local user so you don't have to worry about this UNLESS your Linux distro doesn't have the `id` command, then you'll have to modify the command to your needs but this is a 0.1% chance so you should not have any problem.

### 3.2. Windows or MacOS

To install and start the server you just need to run the next command changing the part between `<>`, those included, following the next guide:

- `<container_name>` is the name of the container. You can use the name of your server like **MyServer** or whatever.
- `<server_port>` is the port the server will listen to. Default port is **42420** so if you only have 1 server you can use that one.
- `<data_folder>` this is the path to the data folder you created on the “2. Create the data folder” part of this guide. It can be absolute (/home/username/myserverdata) or relative (./myserverdata) depending on the folder you're right now.
- `<server_version>` is the version of the game you want to create the server on. For example: **1.20.12, 1.21.0-rc.1…** You can also use generic tags like this ones:
  - `latest` is the latest version, no matter if it's stable or rc.
  - `stable` is the latest stable version.
  - `rc` is the latest rc version.

Example: <container_name> should be changed to MyServer not <MyServer>. <data_folder> should be changed for /serverdata not </serverdata>.

```sh
docker run -dit --name <container_name> -p <server_port>:42420 -v <data_folder>:/data --restart unless-stopped xurxomf/vsds:<server_version>
```

> [!NOTE]
> On Windows, drives like C, D, E… are not used like Windows does. For example, if you want a folder on the C drive you should not use `C:/serverfolder` but `/c/serverfolder`, if you want a folder on the D drive you should not use `D:/serverfolder` but `/d/serverfolder`.

## 4. Customize your server

Now you'll have a server up and running but most of the times you'll want to customize it by adding mods, changing world settings, customizing roles… and of course this is a reeeeally simple task with VSDS so let's get to it!

### 4.1. Stop the server

Remember to change `<container_name>` with the name you used on the “3. Create the server”step of this guide.

```sh
docker stop <container_name>
```

### 4.2. Make changes

Now you can make any changes you want! Here are some basic customizations you can do:

#### 4.2.1. Change server settings, world settings and player roles

To do this, go to the data folder you created on the “2. Create the data folder” step of this guide and edit the serversettings.json following this guide: [https://wiki.vintagestory.at/Server_Config](https://wiki.vintagestory.at/Server_Config).

#### 4.2.2. Install and manage mods

To do this, go to the data folder you created on the “2. Create the data folder” step of this guide and open the `Mods` folder. There you can place all the mods `.zip` files downloaded from the [ModDB](https://mods.vintagestory.at/).

To remove mods just delete the `.zip` file of the mods you want to remove from that folder.

#### 4.2.3. Reset world, player data and mod data

To do this, go to the data folder you created on the “2. Create the data folder” step of this guide and delete the `Saves`(worlds), `Playerdata` or `ModData` folders depending on what you want to delete.

Once you start the server again you'll have a new world, no player data or no mod data depending on what you did.

### 4.3. Start the server again

Remember to change `<container_name>` with the name you used on the “3. Create the server” step of this guide.

```sh
docker start <container_name>
```

## 5. Check logs and execute commands

Some times you'll need to check the logs to find problems or to execute some commands on the server and with this system is really easy. Let's get to it!

### 5.1. Check the logs

There are 2 ways of doing this: Opening the log files or checking the server console if the server is still open.

#### 5.1.1. Check console logs

If the server is still up and running you can easily check the logs with this command:

Remember to change <container_name> with the name you used on the “3. Create the server” step of this guide.

#### 5.1.2. Check file logs

If the server is not up and running, because it crashed or you stopped it, you can still check the game logs on the files stored on the `Logs` folder inside of the folder you created on the “2. Create the data folder” step of this guide.

### 5.2. Execute commands

To execute commands on the server you just need to connect to the server console and do whatever you want. To do this just follow the next steps:

#### 5.2.1. Open the server console

Remember to change `<container_name>` with the name you used on the “3. Create the server” step of this guide.

```sh
docker attach <container_name>
```

#### 5.2.2. Execute the commands

Now that you're inside the console just type and execute the commands you need. You'll see the server responses and everything you need.

#### 5.4.3. Exit the server console

To exit the server console without shutting down the server just press `Ctrl + P, Ctrl + Q` and if that doesn't work then use `Ctrl + C` and this will leave the server running in the background. On Windows, `Ctrl + C` will always stop the container shutting down the server!

> [!NOTE]
> We recommend using `--sig-proxy=false` because some systems prevent the `Ctrl + P, Ctrl + Q` from working due to keyboard shortcuts or other things. With `--sig-proxy=false` you can always leave the container running(not on Windows) and turn it off with `docker stop <container_name>` if needed.