# Getting Started

To start, let's set the .htaccess to make the URLs redirect to your main file.

Place the content below to your **.htaccess**.

`RewriteEngine On`

`RewriteCond %{REQUEST_FILENAME} !-f`

`RewriteCond %{REQUEST_FILENAME} !-d`

`RewriteRule ^(.*)$ index.php?url=$1`


After creating the .htaccess we create our initial file **index.php**