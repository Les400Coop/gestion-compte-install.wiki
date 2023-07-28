### 1. Configure NextCloud Apps

* Login using the admin account and go to the Apps screen (Top right icon/profile -> Apps)
    * Disable the following apps:  First run wizard,  Nextcloud announcements,  Weather status,  Password policy, Support,  Two-Factor TOTP Provider, User Status, Circles
    * Enable the following apps: Social Login, Group folder.

### 2. Create a new OAuth client in Logiciel des Membres

TODO


### 3. Configure the Social Login App in NextCloud

* Click on top right icon -> Administration Settings -> Administration -> Social login
* Add a Custom OAuth2 entry with the following settings:
    * API Base URL: `https://membres.les400coop.fr`
    * Authorize url: `https://membres.les400coop.fr/oauth/v2/auth`
    * Token url: `https://membres.les400coop.fr/oauth/v2/token`
    * Profile url: `https://membres.les400coop.fr/api/v4/user`
    * Client Id: The client Id created in section 2.
    * Client Secret: The client secret created in section 2.
    * Display name claim: `name`
    * Default group: The "all members" group that will be used for the main shared folder. 
