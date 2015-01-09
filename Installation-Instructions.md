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

5. Configure database and Google OAuth credentials
6. Install database
7. Start a worker
8. Start the webapp
