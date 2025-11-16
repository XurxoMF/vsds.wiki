Guide explaining how to update the server to a newer version

# Using already created images

The easiest way to update a server using VSDS is using the already created images from **Docker Hub**. Those images were generated using the exact **Dockerfile** and **entrypoint.sh** from the [GitHub repository](https://github.com/XurxoMF/vsds).

Let's see how to create a server using this images:

## 1. Stop and delete the old server

This will delete the server BUT NOT THE DATA. You'll keep worlds, player data, configs, mods…

### 1.1. Stop the server

Remember to change `<container_name>` with the name you used on the “3. Create the server”step of the “How to use” guide.

```sh
docker stop <container_name>
```

### 1.2. Remove the old server

Remember to change `<container_name>` with the name you used on the “3. Create the server”step of the “How to use” guide.

```sh
docker rm <container_name>
```

### 1.3. Remove the old version (optional)

Remember to change `<server_version>` with the version you used on the “3. Create the server”step of the “How to use” guide.

```sh
docker rmi xurxomf/vsds:<server_version>
```

_This step is not needed but you'll free some disk space by removing it if you don't need it anymore._

## 2. Start the server with the new version

To do this just use the same command you used on the “3. Create the server”step of the “How to use” guide but changing the `<server_version>` for the new one.
Remember to use the same folder you created on the “2. Create the data folder” step of the “How to use” guide!