If you have forgotten your Dropplets password and still have access to the site over FTP:

1. Generate a new password hash using a Wordpress password hash generator such as http://scriptserver.mainframe8.com/wordpress_password_hasher.php
2. Copy the hash. For example, `foo` becomes `$P$92FClR1PMtgLJj8IlheEHyXTFKHX7N1`. 
3. Paste the hash into `config.php` in your Dropplets folder:   
   `$password = '$P$92FClR1PMtgLJj8IlheEHyXTFKHX7N1';`  
   Make sure that the single quotes `'` surround your hash, and that a semicolon `;` is at the end of the line. Save the file.
4. Attempt to log in again. 
