There are a lot of components needed to run TROPoe.  These include the retrieval code itself, the radiative transfer models, the input for the radiative transfer models (e.g., the spectroscopic databases and cloud property scattering databases), standard atmospheres, and more.  All of these components must be installed in a particular configuration to allow the retrieval to work.  This was done on individual computer systems in the past, but would often take a full day to compile the radiative transfer models and get the configuration set up.  This was unsustainable.  We have moved to using Docker containers to create a packaged software system that can easily be downloaded off the internet. 

## What is a container?
A software container is a relatively lightweight executable package of code that contains everything it needs to run.  Thus, software in a container can be run in a standalone manner without any significant dependencies that may be difficult to configure.  In this example, we use a Docker container, as it is an open-source platform that makes it easy to build, deploy, run, and update.  We, the TROPoe developers, build updated container images when we make improvements to the retrieval code, or the radiative transfer models have been updated, or similar improvements.  We then push the new container image to DockerHub, which is a web-based platform very similar to GitHub.  Users, such as yourselves, pull the new container image to your computer and then run it.  This makes updating the codebase extremely easy and robust.

Containers can be run on Linux, Windows, and MacOS environments.  One advantage of using containers is that the environment and software is the same for all users and thus two people running the same data with the same version of the container on different computing systems will get the same answer. 

## Running the code on linux-based (and MacOS) machines

While the container has the required software environment, the code needs access to the data it will process as well as the a priori data needed to constrain the retrieval (more on the a priori dataset latter).  This requires that we “bind” a directory that has our observational data to the container; this process is similar to a network file system (NFS) mount.  Additionally, we need to pass in other information such as the date to process, some control parameters, etc.  We can do this via the command line on a linux / MacOS operating system.

For a unix-based operating system like a linux server or a MacOS computer, we can use either “docker” or “podman” to get and execute the TROPoe software container image.  [Your system administrator may have preferences about which they would like to install / support, but the execution is virtually identical for each.  For this discussion, we will assume we are using docker.]  To get the latest version of the TROPoe software from DockerHub, issue this command:

```docker pull davidturner53/tropoe:latest```

This will pull the software down to your computer.  You will see it updating in layers, as that is how it was built.
Another important command is to see what software images you have on your computer.  This can be done using:

```docker image ls```

In the statements above, replace “docker” with “podman”, if your system only supports the latter.  Note that there are a multitude of other docker (podman) commands available; a quick online search may be informative for you.
Now you are ready to run the TROPoe software package.  We have created a bash shell script to make a simple command line interface, and the script takes care of binding the external directories and passing in the arguments as environmental variables.  This script, run_tropoe_ops.sh, is executed like this:

```run_tropoe_ops.sh date VIPfile priorFile shour ehour verbose dataDir tmpDir imageName```

Where:

* `date` is an 8-digit date of the format yyyymmdd

* `VIPfile` is the name of the VIP file (details on this later).  Note you should enter a relative path starting from `dataDir`

* `priorFile` is the name of the a priori file (details on this later).  Again, use a relative path starting from `dataDir`

* `shour` is the starting hour for the retrievals (usually should be 0 – units are UTC)

* `ehour` is the ending hour for the retrievals (maximum is 24 – again, units are UTC).  Note that if `ehour` <= `shour` then the code will perform a single retrieval at `shour`

* `verbose` dictates how “noisy” the output to the screen is.  The values range from 1 (pretty quiet) to 3 (very noisy)

* `dataDir` is the “head” of the data tree where your input observational data, `VIPfile`, and `priorFile` are located.  

  * Note that the container will map this directory (suppose it is `/home/user/my_input_data`) to the directory `/data` inside the container.  In other words, the file` /home/user/my_input_data/thisfile` will look like `/data/thisfile` from inside the container.
  * Note that the code will expect to find the VIPfile using dataDir/VIPfile, which is why the VIPfile should be a relative path with respect to dataDir.  The same is true for the priorFile.
Also, because of the way the directory binding works, the container can only see directories and files that are in dataDir.  Thus, all of your input data must be in that directory

* `tmpDir` is only used for two purposes: (1) if you have a very fast hard drive that can be used for the input/output files that are created regularly as part of the retrieval process (the radiative transfer models used by TROPoe use temporary files heavily), or (2) you would like to see these temporary files perhaps for debugging purposes.  Note that, by default, TROPoe won’t use this tmpDir; instead it uses a temporary directory inside the container that it can more easily clean up.  Thus, we recommend that you set tmpDir to be the same as dataDir, or perhaps dataDir/tmp.

* `imageName` is the name of the container image you want to run.  When a new TROPoe container is built, we tag it two ways: (1) with the date it was built (as an 8-digit date) and (2) as “latest”.  Thus, general users can always get the latest code by pulling `davidturner53/tropoe:latest` (and this would be the `imageName` you use on that command line).  However, if you desire to run an older version of the code for some reason and you have pulled it down to your computer using the date it was built (e.g., `davidturner53/tropoe:20220809`), then you can execute that version by using that as the `imageName` instead.

## Running the code on Windows machines

This still needs to be developed and tested.  We will use an ASCII file to pass in the input arguments.  Details are coming…
