# User Documentation
### Preparations
Make sure that software is running. To start the software, follow the instructions in the [Build Documentation](https://github.com/amosproj/amos2022ws05-shared-desk-mgmt/wiki/Documentation#build-documentation).
### Workflow
1. Open a browser and navigate to [http://localhost:3000](http://localhost:3000).
![Login Page](https://github.com/amosproj/amos2022ws05-shared-desk-mgmt/blob/develop/Documentation/Screenshot/login_page.png)
2. Create an account via the Register-Dialogue which is opened by clicking the "Register"-Button on the Login-Dialogue.
![Register Page](https://github.com/amosproj/amos2022ws05-shared-desk-mgmt/blob/develop/Documentation/Screenshot/register_page.png)
3. Get in touch with a developer who can approve your registration request.
4. Log in with your credentials.
5. If you don't want to register a new user, log in with the following credentials:  
**E-Mail:** bob.employee@acme.com  
**Password:** test123
6. Once you're logged in, you see the homepage with your most recent bookings.
![Home Page](https://github.com/amosproj/amos2022ws05-shared-desk-mgmt/blob/develop/Documentation/Screenshot/index_page.png)
7. Log out by hitting the "Logout"-Button in the top right corner when you're finished.
#### Book a new desk
1. Click on "Add new booking" in the navigation bar.
2. Now, you can select your preferred time, location, building, room and type of desk. Then hit the "Search for Desk"-Button.
![Add new booking page](https://github.com/amosproj/amos2022ws05-shared-desk-mgmt/blob/develop/Documentation/Screenshot/addBooking_page.png)
3. Afterwards you can see all desks that meet your selected criteria grouped by location.
![Search Results Page](https://github.com/amosproj/amos2022ws05-shared-desk-mgmt/blob/develop/Documentation/Screenshot/searchresult_page.png)
To book a timeslot at a desk, hit the "Book"-Button by the desk and check the input once more.
![Search Results Pop Up](https://github.com/amosproj/amos2022ws05-shared-desk-mgmt/blob/develop/Documentation/Screenshot/searchresult_popup_page.png)
4. Congratulations! You've now booked a desk!
#### Manage your bookings
1. Click on "Bookings" in the navigation bar.
2. Now you can edit or delete your future bookings by using the buttons to the right of each booking.
![Booking Page](https://github.com/amosproj/amos2022ws05-shared-desk-mgmt/blob/develop/Documentation/Screenshot/booking_page.png)

### Admin Workflow
1. Open a browser and navigate to [http://localhost:3000](http://localhost:3000).
2. Log in with your credentials with admin rights or use the following credentials:  
**E-Mail:** alice.admin@acme.com  
**Password:** test123
3. Click on "User Management" in the navigation bar.
4. On the overview-tab you see all registered and approved users. Here, you can edit the user rights and their names.
![Overview Tab](https://github.com/amosproj/amos2022ws05-shared-desk-mgmt/blob/develop/Documentation/Screenshot/user_page_manage_only_admin.png)
5. On the requests-tab you see all users who registered already, but are not yet approved. Here, you can approve or decline the approval requests.
![Requests Tab](https://github.com/amosproj/amos2022ws05-shared-desk-mgmt/blob/develop/Documentation/Screenshot/user_page_request_only_admin.png)
6. Otherwise you can act like a normal user.

# Build Documentation
### Requirements
* Running Docker environment
### Preparations
Check out the GitHub-Repository.
### Build and run
1. Navigate to the src-folder.
2. Run the start.sh script.
3. If you need further guidance, follow the steps in the [build process video](https://github.com/amosproj/amos2022ws05-shared-desk-mgmt/blob/sprint-06-release-candidate/Deliverables/sprint-05/build-process-video-rebuild.mp4).

# Design Documentation
### Software architecture
![Software Architecture](https://github.com/amosproj/amos2022ws05-shared-desk-mgmt/blob/refactore/documentation/Documentation/architecture.png)
### Database model
![Database Model](https://github.com/amosproj/amos2022ws05-shared-desk-mgmt/blob/sprint-06-release-candidate/Documentation/Database%20Model.png)
### Core technologies
* Docker
* .NET
* Next.js
* For more details see [bill of materials](https://docs.google.com/spreadsheets/d/1LUbmaLufCeIq6UPbuvRlQrnZx9TGKXqAJfG-utjM0dc/edit#gid=927854276).