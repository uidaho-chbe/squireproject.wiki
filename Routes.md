# Routes
Here are the agreed upon routes for the project. Follow these for your corresponding sections.

## Project
```
/project
        /create
        /delete/{title} 
        /comments
                 /edit/{projectcomment}
        /view/{title}
        /{title}
```

## Editor
```
/editor
       /create/{projectname}
       /edit/{projectname}
       /rename/{projectname}
       /delete/{projectname}
       /import/{projectname}
       /export/{projectname}
```

## Authentication
```
/login
/register
/password
         /reset
         /reset/{token}
         /email
/loginemail
/logout
```

## Profile
```
/profile
     /view/{username}
     /delete/{username}
     /friends
             /add/{username}
             /remove/{username}
             /view/{username}
             /{username}
     /projects/{username}
     /comments/{username}
     /{username}
```

## Settings
```
/settings
         /editor/{username}
         /chat/{username}
         /profile/{username}
         /project/{username}
```