This wiki explains about some necessary thing we need to know on web developing

1) Create a password protected http auth screen

  * Go to http://www.htaccesstools.com/htpasswd-generator/ and create a password file and store it in a known location
  * open .htaccess file and paste this below

      *#set an environtment variable "auth" if the request starts with "/en"  
SetEnvIf Request_URI ^/en auth=1

*AuthName "Please login to access english part"  
AuthType Basic  
AuthUserFile "/path/to/my/.htpasswd"  

*# first, allow everybody  

Order Allow,Deny  

Satisfy any  

Allow from all  

Require valid-user  

*# then, deny only if required  

Deny from env=auth  

*Link http://serverfault.com/questions/532039/apache-basic-auth-for-a-particular-url  

*##############################################################################################################
  