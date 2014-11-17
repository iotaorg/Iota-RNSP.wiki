02 How to install a copy on linux
=======

How to install locally Iota
----

To install Iota, you basically need:

* one linux machine with internet access
* postgres-9.1 or high
* perl 5.10 or high, perl 5.16 recommend

The environments are tested and supported Linux environments, although it is theoretically possible to run the system on Windows (with ActivePerl). but this is not a guarantee.

Every commit is automatically tested in the [Travis](http://travis-ci.org/AwareTI/Iota).

Installing on debian 6 | ubuntu | debians Like
=====

How debian 6 has no postgres 9.1 directly, you need to `/etc/apt/sources.list`

    # backports for postgres 9.1
    deb http://backports.debian.org/debian-backports squeeze-backports main contrib non-free

PLEASE TRY TO INSTALL postgresql-9.1 BEFORE UPDATING sources.list

That done, run:

    $ apt-get update
    # apt-get -t squeeze-backports install postgresql-9.1
    # apt-get -t squeeze-backports install postgresql-contrib-9.1
    # apt-get -t squeeze-backports install postgresql-contrib postgresql-server-dev-9.1
    # apt-get install build-essential
    # apt-get install bzip2 gzip less git
    # apt-get install nginx
    # apt-get install libexpat1
    # apt-get install libexpat1-dev libxml2-dev
    # apt-get install curl

With all this installed, you now need to configure postgres and nginx. But before we can install the perl version 5 16. The best in this case is to create a user to only install an application and environment modules perls entirely to him.

    # adduser iota-app
    # su iota-app

We will use perlbrew to manage versions of perl on the machine, [more information here](http://sao-paulo.pm.org/equinocio/2011/set/3).

    $ curl -L http://xrl.us/perlbrewinstall | bash
    $ echo "source ~/perl5/perlbrew/etc/bashrc" >> ~/.bashrc
    $ . ~/.bashrc
    $ perlbrew install-cpanm

At the moment, version 16.3 is the latest. How do I know it works in debian 6, sent install without testing. This takes about 20 minutes.

    $  perlbrew -n install perl-5.16.3

If successfully installed, we can change the default version of perl for this user.

    $ perlbrew switch perl-5.16.3

Now we have to install the modules.

I especially like to install the module 'DBD :: Pg' before, because it depends on the running `pg_config` (`binary installed by postgresql-server-dev-9.1`).

    $ cpanm DBD::Pg

after that, download the latest code from Iota.

    $ git clone git://github.com/AwareTI/Iota.git

Switch to branch `production` because only code it is stable.

    $ cd Iota; git checkout production

and now we will install all deps via cpanm.

    $ cpanm -n Module::Install Catalyst::Devel Text::CSV JSON::Any MooseX::Types::JSON
    $ cpanm -n Catalyst::Plugin::Assets
    $ cpanm XML::Simple
    $ cpanm -n App::Sqitch
    $ cpanm -n DBIx::Class
    $ cpanm -n install-deps .

Sometimes not all modules installed at first, so you may need to rerun the `cpanm-n install-deps.`. Remember being installed without testing because I "trust" that they are stable in debian. 

To verify that everything has been installed, you can run:

    $ perl script/iota_server.pl -dr

this will run the development server catalyst. The message on the screen should be:

`HTTP::Server::PSGI: Accepting connections at http://0:3000/` or some module is not installed (and will show what it is). After that, you can stop the process with ctrl + c to make a kill.

>> EDIT NOTE: I guess that will fail because now the server read from database on start, so make the next step and them test this.

Now that we have the project dependencies and running, we need to configure postgres to accept connections for we can create the database.

Go back to the user `root` and enter the user `postgres`.

    $ exit
    # su postgres

Done so, create the database `iota_production` because it does not exist yet.

    $ createdb iota_production

Now you need to release other users to enter their bank:

You need to edit your `/etc/postgresql/9.1/main/pg_hba.conf` to release the connections to the database;

    $ vim /etc/postgresql/9.1/main/pg_hba.conf

add:

    host    iota_production         postgres         127.0.0.1/32          trust

This will release the User `postgres` on `iota_production` from `localhost` machine, not just the User peer postgres.

after editing, you need to reload postgres:

    /etc/init.d/postgresql reload;

>> also you should customize your settings according to your machine. [you can start from here](http://imasters.com.br/artigo/4406/postgresql/otimizando-bancos-postgresql-parte-01/)

Now you can leave the User postgres and reenter the user that you created for the iota.

    $ exit
    # su iota-app

go to the root folder of the project.

Open the file sqitch.conf and configure it to look like the below:

    [core "pg"]
        # client = psql
        username = postgres
        password = in-postgres-we-trust
        db_name =  iota_production
        host = 127.0.0.1

Then run the file deploy to populate the database with tables and functions.

    $ cd Iota
    $ sqitch deploy

>> the database name is by default iota_production and User postgres, but you can change in `iota.conf`

Whenever you need to update the database, run `sqitch deploy` 

That done, you already have a test database populated. To know that everything is working, run:

    prove -j4 -lvr t/

in the end, should the message `All tests successful`.

Web Server
-----

As we intend to use the site online, we need to configure nginx to receive connections.

We will use FastCGI for this. Create a script to raise the catalyst:

`up.sh`

    #!/bin/bash

    source ~/perl5/perlbrew/etc/bashrc

    fuser 8000/tcp -k
    sleep 2

    CATALYST_DEBUG=1 /home/iota-app/Iota/script/iota_fastcgi.pl -l :8000 -n 5 -d 2>/tmp/iota.prod.err 1>/tmp/iota.prod.log

As you can see, I chose port 8000 to climb FastCGI, you can choose another. the number of workers was around 5, you can choose more or less.

To run this script, we first need to install the FastCGI modules for perl:

    $ cpanm FCGI
    $ cpanm FCGI::ProcManager

    $ chmod +x up.sh
    $ ./up.sh

Okay, go back to the user `root 'and enter the edit configuration file nginx.

    $ cd /etc/nginx/sites-available/
    $ vim iota

Within the file, add:

    server {
        server_name domain-of-your-network.com.br;

        location /frontend {
        root /home/iota-app/public_html/;
            autoindex    on;
        }

        location /static/user/ {
            alias /home/iota-app/upload/;
        autoindex on;
        }

        location / {
        add_header Pragma "no-cache";
        add_header Cache-control "no-cache, must-revalidate, private, no-store";
        expires -1s;

        fastcgi_pass 127.0.0.1:8000;

        include /etc/nginx/fastcgi_params;
        fastcgi_param   SCRIPT_NAME     /;
        fastcgi_param   PATH_INFO       $fastcgi_script_name;

        }
    }

Reload nginx:

    $ /etc/init.d/nginx reload

Frontend / administration
------------
The project with the frontend administration [is that other github](http://github.com/AwareTI/Iota-Admin-Frontend).

To install frotend, with the User root, enter the selected folder:

    # cd /home/iota-app
    # mkdir public_html
    # chown www-data:www-data public_html

Take a moment to create a folder to upload files:

    # mkdir upload
    # chown www-data:www-data upload

Among the public_html folder and do the git clone:


    # cd public_html
    # git clone git://github.com/AwareTI/Iota-Admin-Frontend.git

After download, rename the folder Iota-Admin-Frontend for just "frontend"

    # mv Iota-Admin-Frontend frontend

Now it will be possible to access `dominio-da-sua-rede.com.br/frontend/admin` if you have configured your DNS to point to the server.

Within the file `iota.conf` there is a setting called private_path, changes to:

    private_path "/home/iota-app/upload"

Return the User iota app and restart FastCGI:

    # su iota-app
    $ ./up.sh

A little about the database tables
-----

After running the deploy, you have the API with an empty bench, with just a few basic variables registered.

To access before you must configure the network domain. By default, there are two networks with the deployment, and the city of sao paulo.

Plug in the bank and run some commands:

    $ psql -U postgres iota_production

    DELETE FROM "user" where network_id > 1;

    DELETE FROM "network" where id > 1;

    UPDATE "network" SET domain_name='dominio-da-sua-rede.com.br';

Now you have only one network, with the domain-domain your-rede.com.br and Users:

    superadmin@email.com
    adminpref@email.com

passwords: 12345
The main tables are:

* City guard towns System
* Indicator keeps the system indicators
* Institute guard system institutions, which are two. Each institution has its own set of users * to the same cities.
* Network saves the networks, which are fields to group cities.
* User saves the users. all types.
* Variable stores the variables that are used in the indicators
* Variable_value stores the values ​​of each variables for each period of each User.

All other tables are ancillary to these tables.
