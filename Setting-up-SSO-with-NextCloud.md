### A. Configure NextCloud Apps

1. Login using the admin account and go to the Apps screen (Top right icon/profile -> Apps)
    * Disable the following apps:  First run wizard,  Nextcloud announcements,  Weather status,  Password policy, Support,  Two-Factor TOTP Provider, User Status, Circles
    * Enable the following apps: Social Login, Group folder.

### B. Create a new OAuth client in Logiciel des Membres

1. Login using the super admin account and go to https://membres.les400coop.fr/admin -> Gérer les client OAuth
2. Click on "Gérer les services":
    * Click on "Ajouter un Service", complete the form (content doesn't matter) and "Enregistrer".
3. Click on "Nouveau client Oauth":
    * Return URL(s): `<Base URL of NextCloud Instance>/apps/sociallogin/custom_oauth2/400Coop`
    * Grant type(s): `Authorization code`
    * Service: The service created in step 2.
    * Click on "Enregistrer".


### C. Configure the Social Login App in NextCloud

* Click on top right icon -> Administration Settings -> Administration -> Social login
* Add a Custom OAuth2 entry with the following settings:
    * API Base URL: `https://membres.les400coop.fr`
    * Authorize url: `https://membres.les400coop.fr/oauth/v2/auth`
    * Token url: `https://membres.les400coop.fr/oauth/v2/token`
    * Profile url: `https://membres.les400coop.fr/api/v4/user`
    * Client Id: The client Id created in section B.2.
    * Client Secret: The client secret created in section B.2.
    * Display name claim: `name`
    * Default group: The "all members" group that will be used for the main shared folder. 
