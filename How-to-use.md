**[Migrate Data from MSAccess to MySQL]**

set path MSAccess
open C:\AppServ\www\elclient\app\Http\Controllers\MigrateController.php
go to method getMSAccessConnection() on line 26
put MSAcess path
open browser and type
http://localhost/elclient/public/migrate
[Drop all tables on MySQL]

type
http://localhost/elclient/public/migratedd

**[Endpoint]**
//Get all candidates
1.http://localhost/elclient/public/api/cdd
//Get all elections
2.http://localhost/elclient/public/api/el
//Get elections update
2.http://localhost/elclient/public/api/elup/{id}
