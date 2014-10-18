# Configuring the plugins

### EDIT :
You need to be on a web server for the configuration takes changes.

***
You're here because you have the newest version of the loader with the new plugins : Slideshow and Music Player.  
I have added them in this loader and they are by default "not activated". So this part will teach you how to active and configure them. Let's Go !  

***
## The Slideshow plugin
This plugin use the [ResponsiveSlides](http://responsiveslides.com/), and i have made it easy to use.
### Default Slideshow part
``` json
"slideshow" : {
      "active" : false,
      "speed" : 1000,
      "time" : 5000,
      "random" : false,
      "image" : [
        "http://i.ytimg.com/vi/4LRvEYsZNfY/maxresdefault.jpg",
        "http://cloud-4.steampowered.com/ugc/510328173857488907/D3C86C34DCE410D2C4ED0C3AA06F7ED41ECF468A/",
        "http://i.ytimg.com/vi/66_hi3AfwT0/maxresdefault.jpg"
      ]
    }
```
### Options
* `"active" : false` | Set it to `true` to enable it
* `"speed" : 1000` | The slideshow use a fadeout between images. Change the fadeout speed in milliseconds
* `"time" : 5000` | Time between two images, in milliseconds
* `"random" : false` | The order of your images will be randomised
* `"image" : []` | All your images have to be added here.

Exemple : 
``` json
"slideshow" : {
      "active" : true,
      "speed" : 500,
      "time" : 2500,
      "random" : false,
      "image" : [
        "img/img1.png",
        "img/img2.png",
        "img/img3.png"
      ]
    }
```
>  __Note__ : You can use the "img" folder to add your images.
And your slideshow is ready to work :)

***
## The Music Player
This plugin will play your music when your loader is showed.
### Default Music Plugin part
``` json
"music" : {
  "active" : false,
  "file" : "song.wav",
  "volume" : 0.1,
  "title" : "♫ Tommi Salomaa - Rock Runners Soundtrack - Main Theme ♫"
}
```
### Options
* `"active" : false` | Set it to `true` to activate it
* `"file" : "song.wav"`| This is the audio file to play. Place it in you loader folder, or add a new folder and call it here
* `"volume" : 0.1` | This is the volume of the player. You can't use the player when the screen is up on Gmod. So the  volume is at the lowest value. You can change it between 0.1 and 1.
* `"title" : "♫ Tommi Salomaa - Rock Runners Soundtrack - Main Theme ♫"` | This is the title you want to show to yours players. Leave it to blank (ex : `"title" : ""` ) to not show the title.

Exemple : 
``` json
"music" : {
      "active" : true,
      "file" : "nyancat.wav",
      "volume" : 0.5,
      "title" : "Nyan nyan nyan nyan nyan nyan nyan nyan nyan nyan !!!"
    }
```

***
## More ?
If new plugins are added to the loader, this page will be modified. 
Thank you again for downloading this loader :D