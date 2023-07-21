# Configuring Chronos to Run the Script

Chronos is a powerful tool that allows you to automate script execution on your system. Follow the steps below to configure Chronos and run your desired script effectively.

## Step 1: Installing Chronos

* You can install Chronos directly from the Unraid app store. 
* Alternatively, you can explore other installation methods by referring to the [Chronos GitHub repository](https://github.com/simse/chronos).

## Step 2: Docker Configuration

* To begin, allocate an additional path and link it to "/mnt" in both the host and the container. This step ensures that the necessary files are accessible to Chronos during script execution.
* Consider setting the container network type to "Host," although it may not be necessary in all cases. This configuration option optimizes network performance for your Chronos setup.

## Step 3: Configuring Chronos

1. Start by creating a new script within Chronos.
1. Add triggers to determine when the script should run. Personally, I find [chron](https://crontab.guru/) to be a helpful resource for defining trigger patterns based on specific time intervals or schedules.
1. In the Pip requirements box, Paste the contents of the "requirements.txt" to install the required dependencies for your script. Save the changes and proceed to install the pip requirements.
1. Paste the contents of the "plexcache.py" script into the Python script box provided by Chronos.
1. Before proceeding, **make sure to adjust all the variables in the script according to your specific setup and requirements**.
1. Save the script configuration once all the necessary changes have been made.
1. Execute the script within Chronos to start its automated operation.

Below are the accompanying screenshots that illustrate the configuration process:

### Screenshots
![Chronos Docker Container configuration](https://github.com/bexem/PlexCache/assets/13065327/779c6611-92a5-4252-959c-173dda32a9e5)
![Chronos configuration, part1](https://github.com/bexem/PlexCache/assets/13065327/a492ac61-2641-46aa-8202-e56f261d3512)
![Chronos configuration part2](https://github.com/bexem/PlexCache/assets/13065327/b6898a54-b0ce-4bdf-884a-4b39c60a3645)
