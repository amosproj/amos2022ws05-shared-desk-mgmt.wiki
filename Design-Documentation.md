# Technical Design Overview
- we were given requirements by our industry partner regarding the rough technology stack. This included React for Frontend Development as well as .Net with C# in the Backend.
- For the UI no further requirements were given, which is why we first started creating Mockups in Miro, which we then later build
- We decided to go for next.js as a react framework, because ...
- For the authentication we used next-auth, as ...
- For CSS components we used Daisy UI on top of Tailwind CSS, to
- For the database, we went with PostgresSQL, as this is ...
- To ease the development of our application and avoid errors on different machines, we set up a devcontainer which helped tackling this a lot.

##### Table of Contents  
[Software Architecture](#software-architecture)

> [Frontend](##frontend)

> [Backend](##backend)

> [Database](##database)

[API Specification](#api-specification)

[Detailed List of Technology](#detailed-list-of-technology)

# Software architecture
The following image provides an overview of our entire runtime and code components.

![Software Architecture](https://github.com/amosproj/amos2022ws05-shared-desk-mgmt/blob/main/Documentation/architecture.png)

## Frontend
The UI of our applications consists of several pages, which all adhere to a custom design theme we specified, to ensure consistency. We developed many custom react components that we could reuse on several of our pages, to ensure an efficient, yet customized development experience. The Frontend communicates with the backend over several API services we defined, that incorporate response handling to ensure that the user always gets displayed what he needs to know.

## Backend
The Backend consists of the Service Layer, where we defined all the Controllers, the Logical Layer with all the UseCases and the DataAccess Layer which handles all interactions with our Postgres Database. 

## Database
The following image shows our Data Model.

![Database Model](https://github.com/amosproj/amos2022ws05-shared-desk-mgmt/blob/main/Documentation/Database%20Model.png)

# API Specification
[Swagger Documentation](https://amosproj.github.io/amos2022ws05-shared-desk-mgmt/)

# Detailed List of Technology
* Docker
* .NET
* Next.js
* For more details see [bill of materials](https://docs.google.com/spreadsheets/d/1LUbmaLufCeIq6UPbuvRlQrnZx9TGKXqAJfG-utjM0dc/edit#gid=927854276).