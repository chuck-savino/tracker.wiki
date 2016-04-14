
This is a demo app built using my codeigniter project template. A working demo is available for viewing on my website at http://www.csavino.com/demos. Click the CodeIgniter box and don't forget to login with username/password of admin@admin.com/password.

This install is just like any other codeigniter project install except I added a step to seed the new db with schema and test data (provided by your uploading a mysqldump sql file I attached in the resources folder).

***Installation***

1. Copy the files from this package into a new directory on your web server.
2. In application/config/config.php change the 'base_url' to point to the new folder you just created on your webserver using your domain. Also, update the 'cookie_domain' config variable to point to your domain or you will have issues with maintaining info stored in session variables (like logins).
3. Create a new mysql db, update application/config/database.php to point to your new db and set the login credentials. I named my db the same as the new directory I created in step 1: tracker. If you use my tadmin user, be sure to both create it in mysql and grant it all privileges in the new db.
4. To populate the schema and the initial data in your new db, navigate to the application/resources/sample_data folder on your web server, start a MySql command line session and run the sample_data.sql file (source sample_data.sql). You may need to sudo the command to get permission to run it. 
5. The default login username/password is admin@admin.com/password.

Note that I changed the default Ion-auth behavior for remembering logins. When a user closes their browser they are automatically logged out. If you want to keep users logged in until they click the logout button, change $config['remember_users'] to TRUE in application/config/ion_auth.php.

The native 3.06 Codeigniter cross-site request forgery prevention is enabled. The application/config/config.php variable 'csrf_protection' is set to TRUE. csrf protection will be handled automatically if you use form_open in the Form Helper. If not using the Form Helper on a form, please refer to the CI 3.0 doc to learn how to enable it for csrf protection manually or your form will not submit.
