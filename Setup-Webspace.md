1. SSH into squireproject.com with the user/pass we created in class meeting
2. generate ssh key on the server (see below)
    - $ ssh-keygen -t rsa -b 4096 -C "netid@vandals.uidaho.edu"
3. add ssh key to github (see below)
    - $ head ~/.ssh/id_rsa.pub
    - copy and paste into github key mangement
4. fork and clone the project
    - navigate to https://github.com/uidaho/squireproject browser, click fork.
    - $ git config --global push.default simple
    - $ git clone git@github.com:[username]/squireproject.git
5. go into the project folder
    - $ cd squireproject
6. install pre-req packages with composer
    - $ composer install
7. edit your .env
    - $ cp .env.example .env
    - $ nano .env
8. generate application
    - $ php artisan key:generate
9. perms
    - $ find ~/squireproject/storage -type d -exec chmod 775 {} +      
    - $ find ~/squireproject/storage -type f -exec chmod 664 {} +
10. go to https://USERNAME.squireproject.com/ and you should not see any errors. (just Laravel5 for now)