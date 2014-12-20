#NOTE: these instructions are for version Alpha 1.0. These instructions will not reflect the process used in the production version.

1. download .zip file of the latest stable build from the project's main page
2. Unzip the contents of the .zip file onto a folder on your computer. Remember where this folder is located.
3. Open the file settings.php in notepad and follow the instructions to set up the details of your blog.
4. Either you or your server web administrator open the file login.php and fill out your mySQL connection information.
5. FTP the all of the unzipped files onto the wwwroot of your server. For help with this, see below.
6. visit _yourdomain.com_/doc/starthere.txt and follow the instructions there to set up your installation. If you get a 401 error, you are most likely using a version of DynaPage that does not support SQL connections.
7. Visit _yourdomain.com_/index.php. If you see an error stating that there are no posts, congratulations! you have set up DynaPage sucessfully! If you see another error or you get a 404 or a 503 error, see below.

If you were able to set up DynaPage, go over to the Getting Started page to learn how to customize your installation and write your first post.

Troubleshooting
=================
If you encountered errors, see the following sections.

404 Error
This error is caused by a missing file. Check to see that you used FTP on the correct files and that they were moved to the correct directory on the server.

503 And Other Errors
This probably means that you have not installed the newest version of PHP. Either that or your web server software is broken. Ask your server administrator for help.

"Windows cannot find a program to open this file"
If you see this or a similar error, your computer is not configured on how to open .php files. For Windows users, right click on the file and click "Open With...". Select notepad from the list. For all other operating systems, check out Notepad++.