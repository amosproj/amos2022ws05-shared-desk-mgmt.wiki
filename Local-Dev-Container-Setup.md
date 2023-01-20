This explains how to configure the local devcontainer for development.

## Requirements
- Docker Installation
- Visual Studio Code
- [Dev Container Extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)

## How-To
First you need to checkout the repository.

Then open it in Visual Studio Code.

In the folder `.devcontainer` you need to create a file with the name `.env` and the following content:
```env
EMAIL__PSW=Your email password
```

For additional smtp settings take a look into the `docker-compose.yml` inside the `.devcontainer` folder.

Click on the Icon on the bottom left. (1) And then klick on "Reopen in Container" (2)
![](https://raw.githubusercontent.com/amosproj/amos2022ws05-shared-desk-mgmt/develop/Documentation/Screenshot/DevContainerStart.png)

Now the Dev Container should build and Visual Studio Code should open again inside the container.
Now you can start the frontend by navigating into `src/deskstar-frontend` using the Visual Studio Code Terminal and running
```bash
yarn
```
to install the dependencies and
```
yarn dev
```
to start the frontend dev server on port 3000.

For the backend you need to navigate into `src/deskstar-backend/Deskstar` and run `./run.sh` in a separate terminal.
