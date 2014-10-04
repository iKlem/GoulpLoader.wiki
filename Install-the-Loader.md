# Welcome to the Wiki

Welcome and thank you for downloading the __GoulpLoader__.  
This page will show you how to install the loader.

***
## The "config.json" file
First of all, go upload the files in a web server. After that, go into "config.json" to start configuring your loader, it will be like that :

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

In this file, you can modify only the value in the rights.  
So if you have a "Hello World" Gmod serveur, your first change in the file will be :
``` json
{
    "server": {
        "name": "Hello World Server",
        "banner": "THE/PATH/TO/YOUR/BANNER.SOMETHING"
    },
    ...
} 
```

You can add some rules in this file. For each rule you want to add, you have to add the `"line" : "SOMETHING"` each time. It will be something like that :
``` json
{
    "rules" : [
        { "line" : "First Rule: The Doctor always lie" },
        { "line" : "Don't talk like that, be cool" },
        { "line" : "Gafra Gafra Gafra Gafra Gafra ..."},
        ... ...
    ]
}
```

Your file will be like that :
``` json
{
    "server": {
        "name": "Hello World Server",
        "banner": "img/BANNER.SOMETHING"
    },
    "rules" : [
        { "line" : "First Rule: The Doctor always lie" },
        { "line" : "Don't talk like that, be cool" },
        { "line" : "Gafra Gafra Gafra Gafra Gafra ..."}
    ]
} 
```

And you haved configured your new Loader for your Gmod server :D

***
## The "user.css" file

This file contains all colors and tweaks to be modified by you. It contains informations to know what elements you will modified. I don't think i'll explain this one.

***
## Your "server.cfg"
To link the loader to your server you ned to modify the "server.cfg" file in your Gmod server.  
To do this, you add this line anywhere : `sv_loadingurl "http://yourwebserver.something/if_you_have_put_a_folder"`.  
For exemple, for my "Hello World" server, it will be like that `sv_loadingurl "http://helloworld.domain/loader"`
> This link is here for exemple. It's not a reel link.  
And reboot, or start your server and Tadaa !

***
I want to apologise for my english, and thank you again for downloading the loader.  
Don't hesitate to Star this project, or donate, or send me your server address to see what have you done with the loader ;)  

***
Next Page : [Configure the plugins](https://github.com/Multigaming-community/GoulpLoader/wiki/Configure-the-plugins)