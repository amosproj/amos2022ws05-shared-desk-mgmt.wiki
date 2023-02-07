##### Table of Contents  
[Preparations](#preparations)

[User Workflow](#user-workflow)

[Admin Workflow](#admin-workflow)
# Preparations
There are two options:
1. Make sure that the software is running. To start the software, follow the instructions in the [Build Documentation](https://github.com/amosproj/amos2022ws05-shared-desk-mgmt/wiki/Build-Documentation).
2. Use the [production server](http://deskstar.de).
# User Workflow
1. Open a browser and navigate to [http://localhost:3000](http://localhost:3000) or [http://deskstar.de](http://deskstar.de).
![Login Page](https://github.com/amosproj/amos2022ws05-shared-desk-mgmt/blob/develop/Documentation/Screenshot/login_page.png)
2. Create an account via the Register-Dialogue which is opened by clicking the "Register"-Button on the Login-Dialogue.
![Register Page](https://github.com/amosproj/amos2022ws05-shared-desk-mgmt/blob/develop/Documentation/Screenshot/register_page.png)
If you also want to register your company, you can check the checkbox.
![Register new Company](https://github.com/amosproj/amos2022ws05-shared-desk-mgmt/blob/develop/Documentation/Screenshot/register_page_company.png)
3. Get in touch with a developer or your company admin who can approve your registration request.
4. Log in with your credentials.
5. If you don't want to register a new user, log in with the following credentials:  
**E-Mail:** bob.employee@acme.com  
**Password:** test123
6. Once you're logged in, you see the homepage with your upcoming bookings.
![Home Page](https://github.com/amosproj/amos2022ws05-shared-desk-mgmt/blob/develop/Documentation/Screenshot/index_page.png)
7. When you've got a booking for today, you can perform a Check-In.
![Home Page_checkedin](https://github.com/amosproj/amos2022ws05-shared-desk-mgmt/blob/develop/Documentation/Screenshot/index_page2.png)
8. Feel free to look around and use the other functions as shown below.   
9. Log out by hitting the "Logout"-Button in the left bar when you're finished.
## Book a new desk
1. Click on "Book a desk" in the sidebar.
![Book a desk](https://github.com/amosproj/amos2022ws05-shared-desk-mgmt/blob/develop/Documentation/Screenshot/addBooking_page.png)
2. Now, you can select your preferred start and end time, location, building, room and type of desk or filter via the collapse components. All desks meeting your criteria will be shown with their booked state and you can book an available desk.
![Book a desk - Available Desks](https://github.com/amosproj/amos2022ws05-shared-desk-mgmt/blob/develop/Documentation/Screenshot/addBooking_page1.png)
3. To book a timeslot at a desk, hit the "Book"-Button by the desk. If the desk is available you will be informed.
![Book a desk - Booking](https://github.com/amosproj/amos2022ws05-shared-desk-mgmt/blob/develop/Documentation/Screenshot/addBooking_page2.png)
4. Congratulations! You've now booked a desk!
![Book a desk - Booking Successful](https://github.com/amosproj/amos2022ws05-shared-desk-mgmt/blob/develop/Documentation/Screenshot/addBooking_page3.png)
## Manage your bookings
1. Click on "Bookings" in the sidebar.
2. Now you can edit or delete your future bookings by using the buttons to the right of each booking.
![Booking Page](https://github.com/amosproj/amos2022ws05-shared-desk-mgmt/blob/develop/Documentation/Screenshot/booking_page.png)

P.S.: If you log in during december, you can find a santa hat on our logo.

![Logo with santa hat](https://github.com/amosproj/amos2022ws05-shared-desk-mgmt/blob/develop/Documentation/Screenshot/logo_christmas.jpg)

# Admin Workflow
1. Open a browser and navigate to [http://localhost:3000](http://localhost:3000) or [http://deskstar.de](http://deskstar.de).
2. Log in with your credentials with admin rights or use the following credentials (not working on the production server):  
**E-Mail:** alice.admin@acme.com  
**Password:** test123
4. Feel free to look around and use the user functions and the admin functions as shown below.   
5. Log out by hitting the "Logout"-Button in the side bar when you're finished.
## User Management
1. Click on "User Management" in the sidebar.
![Overview Tab](https://github.com/amosproj/amos2022ws05-shared-desk-mgmt/blob/develop/Documentation/Screenshot/user_page_manage_only_admin.png)
2. In the overview-tab you see all registered and approved users. Here, you can edit the user's rights and their names. You can also delete users by clicking on the trash can icon.
![Edit User Modal](https://github.com/amosproj/amos2022ws05-shared-desk-mgmt/blob/develop/Documentation/Screenshot/user_page_manage_edit_only_admin.png)
![Delete User Modal](https://github.com/amosproj/amos2022ws05-shared-desk-mgmt/blob/develop/Documentation/Screenshot/user_page_manage_delete_only_admin.png)
![Update Rights Modal](https://github.com/amosproj/amos2022ws05-shared-desk-mgmt/blob/develop/Documentation/Screenshot/user_page_manage_makeAdmin_only_admin.png)
3. On the requests-tab you see all users who registered already, but are not yet approved. Here, you can approve or decline the approval requests.
![Requests Tab](https://github.com/amosproj/amos2022ws05-shared-desk-mgmt/blob/develop/Documentation/Screenshot/user_page_request_only_admin.png)
4. On the restore-tab you can restore user, you have deleted. Therefor click on the green icon.
![Restore Tab](https://github.com/amosproj/amos2022ws05-shared-desk-mgmt/blob/develop/Documentation/Screenshot/user_page_restore_only_admin.png)
## Resource Management
1. Click on "Resource Management" in the sidebar.
2. You find a button to add new resources in the top right corner.
3. Select the resource type with the button next to it.
![Ressource Management Overview](https://github.com/amosproj/amos2022ws05-shared-desk-mgmt/blob/develop/Documentation/Screenshot/resourceManagement_only_admin.png)
4. You can use the filters to list the resources you want to manage.
![Ressource Management Deskslist](https://github.com/amosproj/amos2022ws05-shared-desk-mgmt/blob/develop/Documentation/Screenshot/resourceManagement_desks_only_admin.png)
5. On the overview-tab you see all active resources. Here, you can edit the resources. You can also delete resources by clicking on the trash can icon. ![RessourceManagementEdit](https://github.com/amosproj/amos2022ws05-shared-desk-mgmt/blob/develop/Documentation/Screenshot/resourceManagement_editDesk_only_admin.png)![Ressource Management Delete Modal](https://github.com/amosproj/amos2022ws05-shared-desk-mgmt/blob/develop/Documentation/Screenshot/resourceManagement_deleteDesk_only_admin.png)
6. Click on "Archived Resources" in the side bar to restore deleted resources.
![Restore Resources Page](RessourceManagementEdit)![Ressource Management Delete Modal](https://github.com/amosproj/amos2022ws05-shared-desk-mgmt/blob/develop/Documentation/Screenshot/resourceManagement_restoreDesks_only_admin.png)