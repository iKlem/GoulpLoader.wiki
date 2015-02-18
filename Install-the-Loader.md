# Welcome to the Wiki

Welcome and thank you for downloading the __GoulpLoader__.  
This page will show you how to install the loader.

***
## The "config.json" file
First of all, go upload the files in a web server. After that, edit "config.json" to start configuring your loader. It will look somewhat like this:

### Default config.json
``` json
{
    "server": {
        "name": "GoulpLoader",
        "banner": "img/banner.png"
    },
    "rules": [
      {"line" : "HERE ARE ALL THE RULES YOU WANT TO SHOW FOR YOUR USERS."},
      {"line" : "THERE IS A LIMIT OF 8 LINES."},
      {"line" : "DON'T USE THE <b>&lt;br&gt;</b> TAG TO JUMP LINES. IT WILL BE AUTOMATIC !!!"}
    ]
}
```

In this file, you can only edit the values after the : character.  
So if you have a "Hello World" GMod server, your first change in the file would be:
``` json
{
    "server": {
        "name": "Hello World Server",
        "banner": "THE/PATH/TO/YOUR/BANNER.SOMETHING"
    },
    ...
} 
```

You can add some rules (maximum of 8 lines) in this file. For each rule you want to add, you have to add the `"line" : "SOMETHING"`. It will look something like this:
``` json
{
    "rules" : [
        { "line" : "First Rule: The Doctor always lies." },
        { "line" : "Don't talk like that, be cool!" },
        { "line" : "Gafra Gafra Gafra Gafra Gafra ..."},
        ... ...
    ]
}
```

Example:
``` json
{
    "server": {
        "name": "Hello World Server",
        "banner": "img/BANNER.SOMETHING"
    },
    "rules" : [
        { "line" : "First Rule: The Doctor always lies." },
        { "line" : "Don't talk like that, be cool!" },
        { "line" : "Gafra Gafra Gafra Gafra Gafra ..."}
    ]
} 
```

And you have now configured your new Loader for your GMod server :D

***
## The "user.css" file

This file contains all colors and css tweaks to be modified by you. It contains comments on what you may modify. I won't explain this one here.

***
## Your "server.cfg"
To link the loader to your server you need to modify the "server.cfg" file in your GMod server.  
To do this, you add this line anywhere in that file: `http://yourwebserver.something/folder_if_you_have_one"`.  
For example, for my "Hello World" server, it will be like this: `sv_loadingurl "http://helloworld.com/loader"`
> This link is here for an example. It's not a real link.  
Then restart your server and Tadaa!

***
I want to apologize for my English, and thank you again for downloading the loader.  
Don't hesitate to Star this project, or donate, or send me your server address to show me what you have done with the loader ;)  

***
Next Page : [Configuring the plugins](https://github.com/Multigaming-community/GoulpLoader/wiki/Configure-the-plugins)