## Installing on Ubuntu (e.g. iPlant Atmosphere or Amazon EC2)

1. Login over ssh

        ssh username@x.x.x.x

2. Install packages
    
        sudo apt-get install git postgresql libpq-dev ruby bundler

3. Clone traitdb repo

        git clone https://github.com/NESCent/TraitDB.git
       
4. Install dependencies

        cd TraitDB
        bundle install

5. Create a postgres user 

       sudo -u postgres createuser -d traitdb_prod -P # will prompt for a password

5. Obtain a Google App ID and app secret from Google Developer Console. 
- Start here: https://github.com/zquestz/omniauth-google-oauth2#google-api-setup
- Click Credentials, and OAuth2 _Create new Client ID_
  - Redirect URI: http://<your-server:3000>/users/auth/google_oauth2/callback
  - Javascript Origins: http://<your-server:3000>

6. Configure database and Google OAuth credentials

        export TRAITDB_PG_PROD_USER="traitdb_prod"
        export TRAITDB_PG_PROD_PASS="your_password_here"
        export TRAITDB_GOOGLE_APP_ID="xxxxx.apps.googleusercontent.com"
        export TRAITDB_GOOGLE_APP_SECRET="xXxXxXXX"

7. Install the database

        rake db:create

7. Start a worker
8. Start the webapp