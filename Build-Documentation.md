# Production Build 
## Preparations
* Docker Installation
* Environment for .sh scripts
## Build Process
1. Clone git repository
2. navigate in the src-folder
3. Copy the `.env.template` file to `.env.local`
4. Add the necessary settings to the `.env.local` or change it.

The frontend should now be reachable on `http://localhost:3000`. After that you should be able to register, login and use the software.
If you need further informations, please look at the [build process video](https://raw.githubusercontent.com/amosproj/amos2022ws05-shared-desk-mgmt/main/Deliverables/sprint-05/build-process-video-rebuild.mp4) or conact the developers.

5. OPTIONAL: If you want to fill the database with our dummy-data you can use the following command:

```bash
docker exec -i deskstar_postgres psql -U postgres deskstar < ./deskstar-db/dummy-data.sql
```

The dummy data already contain some companies you can use and also some test users. You can find further information in the [user documentation](https://github.com/amosproj/amos2022ws05-shared-desk-mgmt/wiki/User-Documentation).

This explains how to configure the local devcontainer for development.

# Local Dev Setup (Containered)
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
![](https://raw.githubusercontent.com/amosproj/amos2022ws05-shared-desk-mgmt/main/Documentation/Screenshot/DevContainerStart.png)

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
