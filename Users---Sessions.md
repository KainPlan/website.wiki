## Users / Sessions

_Please, identify yourself!_

---

User-Accounts are only createable by KainPlan administrators, since they are only to be used for management purposes. At least in the current version, we don't plan on adding a "register" / "sign-up" page, since common users do not need to be identified.

### Overview

Both user accounts and sessions are stored in a MySQL-Database which is accessed via the [[`db.js` module|Server-Side-Files-Documentation]].

### Users

User-entities are stored in the `users` table and contain the user's login credentials, as well as further information relevant to KainPlan's functionality.

