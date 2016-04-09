1. SSH into squireproject.com with the user and password we created in the class meeting.
2. Generate ssh key on the server:
    * `$ ssh-keygen -t rsa -b 4096 -C "CHANGE_ME@vandals.uidaho.edu"`
3. Add your new public key to github.com:
    * `$ cat ~/.ssh/id_rsa.pub`
    * copy and paste this string into github key management https://github.com/settings/keys
4. Clone the Squire Project files into your home directory:
    * `$ git config --global push.default simple`
    * `$ git clone git@github.com:uidaho/squireproject.git`
5. Change directory to the project folder:
    * `$ cd ~/squireproject`
6. Install the project's library pre-reqs with composer:
    * `$ composer install`
7. Edit your individual .env environment file to include your username and mysql db password:
    * `$ cp .env.example .env`
    * `$ nano .env`
8. Generate application key for encrypting protected data:
    - `$ php artisan key:generate`
9. Set permissions on the storage folder:
    - `$ find ~/squireproject/storage -type d -exec chmod 775 {} +`
    - `$ find ~/squireproject/storage -type f -exec chmod 664 {} +`
10. Navigate to https://USERNAME.squireproject.com/ and bask in the awesomeness that is the Squire Project.