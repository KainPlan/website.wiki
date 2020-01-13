## Directory Structure

If you have ever taken a look at the contents of our repository, you will have noticed the following filesystem structure:

```
website
|
|- lib
|  |- db.js
|  |- session.js
|  |- db.json
|  |- sessions.json
|- public
|  |- ...
|- res
|  |- maps
|  |  |- ...
|  |- scss
|  |  |- ...
|- server.js
|- server.log
```
_Note that some of the files listed above are not actually included in the repository, since they are either config- or log-files._

### lib

The `lib` folder contains different Node modules and their configuration files - all of them essential to the server's proper functionality.

#### db.js

This is the database-access module. All functions necessary for storing and retrieving data from the MySQL-Database housing user- and session-data ([[Users / Sessions|Users---Sessions]]) are implemented here. The following are some of the most important ones: 

##### `get_user(uname: string, cb: (err: Error, user: KPUserEntry))`

As the name suggests, this function is used to retrieve a user's entry from the `users` table. (Attributes of users are mentioned in [[Users / Sessions|Users---Sessions]]).

What it will pretty much do is, execute the following SQL-Query ...

```
SELECT  *
FROM    users
WHERE   uname = [uname];
```

... and, dependent on whether or not successful, call `cb` with the given error and no result or call `cb` with no error and the according user-entry.

##### `add_session(s: KainSession, cb: (err: Error))`

This function's purpose is to create a new session-entry in the `sessions` table based on the given `KainSession`'s properties' values.

The following SQL-Query will be executed with the given values:

```
INSERT INTO sessions (ip, token, uname) VALUES([s.ip], [s.token], [s.uname]);
```

If the query fails, `cb` will receive the error in question, otherwise, `err` is `null`.

##### `get_priv(pid: int, cb: (err: Error, priv: KPPrivEntry)`

Used to get the set of privileges specified by the given `pid` (privilege id). _For a better understanding of privileges have a look at [[Users / Sessions|Users---Sessions]]_

```
SELECT  *
FROM    privs
WHERE   id = [pid];
```
