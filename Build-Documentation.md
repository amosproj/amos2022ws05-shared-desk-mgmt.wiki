# Preparations
* Docker Installation
* Environment for .sh scripts
# Production Build Process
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