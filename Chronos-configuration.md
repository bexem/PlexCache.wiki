# How to configure Chronos to run the script

### Install chronos 
* From Unraid app store.
* [Using other methods](https://github.com/simse/chronos).

### Docker configuration
1. Allocate an additional path to the default ones and direct it to "/mnt" in both the host and the container. 
1. Set the container network type: to Host. (Not always necessary)

### Configure chronos
1. Create a new script.
1. Add triggers (I personally prefer [chron](https://crontab.guru).
1. Type "plexapi" in the Pip requirements box, save and then press "Install pip requirements.".
1. Paste the contents of the plexoncache.py script in the Python script box.
1. Change the path of the script_folder variable accordingly before proceeding. 
1. Save the script and execute it. 


***

## Screenshots
![Chronos Docker Container configuration](https://github.com/bexem/PlexCache/assets/13065327/779c6611-92a5-4252-959c-173dda32a9e5)
![Chronos configuration, part1](https://github.com/bexem/PlexCache/assets/13065327/a492ac61-2641-46aa-8202-e56f261d3512)
![Chronos configuration part2](https://github.com/bexem/PlexCache/assets/13065327/b6898a54-b0ce-4bdf-884a-4b39c60a3645)
