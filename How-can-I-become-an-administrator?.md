Just connect to the mysql service through **docker-compose**:
```
docker-compose exec mysql mysql -u admin -p
```
You can use your own credentials, after you have logged in, execute the following:
```sql
use logindb;
CALL setAdmin('my-username');
```
You must pass to the stored procedure the username to whom you want to grant the role of administrator.

Obviously, the user account must be created beforehand.

The last step is to log in again for the server to generate a new token with the new role.