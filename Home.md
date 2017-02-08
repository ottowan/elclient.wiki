**[Migrate Data from MSAccess to MySQL]**

1. set path MSAccess 
   - open C:\AppServ\www\elclient\app\Http\Controllers\MigrateController.php  
   - go to method getMSAccessConnection() on line 26
   - put MSAcess path
2. open browser and type 
   - http://localhost/elclient/public/migrate

**[Drop all tables on MySQL]**

1. type 
   - http://localhost/elclient/public/migratedd


**[Endpoint]**

> Get all candidates
* http://localhost/elclient/public/api/cdd

>Get all elections
* http://localhost/elclient/public/api/el

>Get elections update
* http://localhost/elclient/public/api/elup/{id}



