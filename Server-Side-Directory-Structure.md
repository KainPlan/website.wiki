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

#### _db.js_

This is the database-access module. All functions necessary for storing and retrieving data from the MySQL-Database housing user- and session-data ([[Users / Sessions|Users---Sessions]]) are implemented here.

##### `get_user(uname: string, cb: (err: Error, user: KPUserEntry))`

As the name suggests, this function is used to retrieve a user's entry from the `users` table. (Attributes of users are mentioned in [[Users / Sessions|Users---Sessions]]).

What it will pretty much do is, execute the following SQL-Query ...

```
SELECT  *
FROM    users
WHERE   uname = [uname];
```

... and, dependent on whether or not successful, call `cb` with the given error and no result or call `cb` with no error and the according user-entry.


##### `get_priv(pid: int, cb: (err: Error, priv: KPPrivEntry)`

Used to get the set of privileges specified by the given `pid` (privilege id). _For a better understanding of privileges have a look at [[Users / Sessions|Users---Sessions]]_

```
SELECT  *
FROM    privs
WHERE   id = [pid];
```

##### `add_session(s: KainSession, cb: (err: Error))`

This function's purpose is to create a new session-entry in the `sessions` table based on the given `KainSession`'s properties' values.

The following SQL-Query will be executed with the given values:

```
INSERT INTO sessions (ip, token, uname) VALUES([s.ip], [s.token], [s.uname]);
```

If the query fails, `cb` will receive the error in question, otherwise, `err` is `null`.

##### `get_session(addr: string, token: string, cb: (err: Error, sess: KainSession))`

This function retrieves the session-entry corresponding to the two identifying factors: `addr` (IP-Address) and `token` if it exists.

```
SELECT  ip, token, uname,
        TIMESTAMPDIFF(MINUTE, timestamp, NOW()) "min"
FROM    sessions
WHERE   ip = [addr]
        AND token = [token];
```

##### `use_session(addr: string, token: string, cb: (err: Error))`

In unison with its name, this function "uses" a session - it updates its `timestamp`.

```
UPDATE  sessions
SET     timestamp = NOW()
WHERE   ip = [addr]
        AND token = [token];
```

##### `del_outtimed_sessions(timeout: int, cb: (err: Error))`

Once again, as the name suggests, this function deletes all sessions that haven't been used for a minimum of `timeout` minutes - if it fails, it will call `cb` with the corresponding error.

```
DELETE FROM sessions
WHERE       TIMESTAMPDIFF(MINUTE, timestamp, NOW()) >= [timeout];
```

#### _session.js_

This is the session-control module. All interactions with sessions will have to use this module's functions. _For more information on Sessions see [[Users / Sessions|Users---Sessions]]._

Most functions will involve calls to the `db` module, in order to store and retrieve session info from the database.

##### `KainSession`

This is the class representation of a session-entry which contains the most important attributes for session handling.

```
-----------------
|   KainPlan    |
-----------------
| ip: string    |
| token: string |
| uname: string |
-----------------
```

##### `new(addr: string, uname: string, cb: (err: Error, sess: KainSession))`

Self-explanatory - Creates a new session with the given values and stores it in the database ([`db.add_session`](#add_sessions-KainSession-cb-err-Error)). The token will be 8 random hex-encoded bytes (=> 16 chars).

##### `get(addr: string, token: string, cb: (err: Error, sess: KainSession))`

Will get the corresponding session-entry from the database ([`db.get_session`](#get_sessionaddr-string-token-string-cb-err-Error-sess-KainSession)) and call `cb` with it. The error - if any occurred - will also be passed to `cb`.

##### `use(sess: KainSession, cb: (err: Error))`

Calls [`db.use_session`](#use_sessionaddr-string-token-string-cb-err-Error) with the values specified by `sess`. Therefore, it "uses" a session, so to speak - it updates its timestamp.

##### `verify_request(req: express.Request, res: express.Response, cb: (err: Error, sess: KainSession), err_hndlr: (err: Error, res: express.Response))`

