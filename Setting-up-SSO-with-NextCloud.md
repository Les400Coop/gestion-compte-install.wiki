### A. Configure NextCloud Apps

1. Log into NextCloud using the admin account and go to the Apps screen (Top right icon/profile -> Apps)
    * Disable the following apps:  First run wizard,  Nextcloud announcements,  Weather status,  Password policy, Support,  Two-Factor TOTP Provider, User Status, Circles
    * Enable the following apps: Social Login, Group folder.

### B. Create a new OAuth client in Logiciel des Membres

1. Log into the Logiciel des Membres using the super admin account and go to https://membres.les400coop.fr/admin -> Gérer les client OAuth
2. Click on "Gérer les services":
    * Click on "Ajouter un Service", complete the form (content doesn't matter) and "Enregistrer".
3. Click on "Nouveau client Oauth":
    * Return URL(s): `<Base URL of NextCloud Instance>/apps/sociallogin/custom_oauth2/400Coop`
    * Grant type(s): `Authorization code`
    * Service: The service created in step 2.
    * Click on "Enregistrer".

![Screenshot 2023-07-28 at 18-14-27 Esapce membres @ Les 400 Coop](https://github.com/Les400Coop/gestion-compte-install/assets/1915165/b15c780a-d18a-494b-9fde-d343d0e47654)

### C. Configure the Social Login App in NextCloud

1. Log into NextCloud using the admin account, click on top right icon -> Administration Settings -> Administration -> Social login
2. Check the following settings:
    * "Prevent creating an account if the email address exists in another account"
    * "Update user profile every login"
    * "Disable notify admins about new users"

![Screenshot 2023-07-28 at 17-49-44 Social login - Administration settings - Nextcloud](https://github.com/Les400Coop/gestion-compte-install/assets/1915165/732c22c5-5906-472c-ac4d-c78bc943948e)

3. Add a Custom OAuth2 entry with the following settings:
    * Internal Name: 400Coop
    * Title: 400Coop
    * API Base URL: `https://membres.les400coop.fr`
    * Authorize url: `https://membres.les400coop.fr/oauth/v2/auth`
    * Token url: `https://membres.les400coop.fr/oauth/v2/token`
    * Profile url: `https://membres.les400coop.fr/api/v4/user`
    * Client Id: The client Id created in section B.2.
    * Client Secret: The client secret created in section B.2.
    * Display name claim: `name`
    * Default group: The "all members" group that will be used for the main shared folder. 

![Screenshot 2023-07-28 at 17-50-13 Social login - Administration settings - Nextcloud](https://github.com/Les400Coop/gestion-compte-install/assets/1915165/64e2c629-235a-41d1-b35b-a58328f51390)

![Screenshot 2023-07-28 at 17-50-37 Social login - Administration settings - Nextcloud](https://github.com/Les400Coop/gestion-compte-install/assets/1915165/70d6539f-7c28-4791-a7ce-52d06d91c122)

### D. Try the SSO login flow

1. Go the NextCloud's login page and click on "Login with 400Coop" to test the full SSO flow.

![Screenshot 2023-07-28 at 18-26-06 Nextcloud](https://github.com/Les400Coop/gestion-compte-install/assets/1915165/f0e4a4f7-769a-4e8b-9721-377f61100912)