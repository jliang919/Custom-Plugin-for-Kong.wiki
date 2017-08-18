**# Open API Interns Project - Rate Limiting Plugin with Redis Clusters**
# Purpose

How to make a custom plugin in Kong using Docker Containers. This specific document gives an example of how to make a rate-limiting custom plugin that uses a redis-cluster as the counter for the runtime calls. Additional step by step process of how to code the rate limiting custom plugin with a redis cluster as its database is written later in the document.
 
# Prerequisites
* Knowledge of how Docker containers work
* Knowledge of Kong
* Knowledge of Dockerfiles
* Uses an open source rcluster library (https://github.com/standsun/rcluster.lua)
 
# Custom Plugin Steps
First and foremost, Kong's documentation gives some description on how to make custom plugins. However, it does not go into how to make it with docker containers, and it can be difficult to read. Check out there documentation => https://getkong.org/docs/0.11.x/plugin-development/distribution/
 
For this example, create a custom plugin that is called redis-rate-limiting. This plugin will have the same exact code as the regular rate-limiting plugin.
* create a directory for your custom plugin
* make a directory with the name of your plugin here (redis-rate-limiting)
* cd into that folder
* In this folder you should make a rockspec file with the name of your plugin and version details (For my example: redis-rate-limiting-1.0.1.rockspec) 
* In this rockspec file, specify the path of your files in the module table
  * (EX: ["kong.plugins.redis-rate-limiting.handler"] = "kong/plugins/redis-rate-limiting/handler.lua") 
  * CAREFUL: do not specify just rate-limiting as your directory because it will call Kong's files, instead of your custom plugin files that you created
  * https://github.com/luarocks/luarocks/wiki/Creating-a-rock tells you how to make a rockspec file 
* make a directory called kong
* cd into that directory
* make a directory called plugin
* cd into that directory
* make a directory with the name of your plugin (redis-rate-limiting) 
* cd into that directory
* copy all of the files in the regular rate-limiting plugin folder inside of this folder

The resulting path should look like the following (going off of my redis-rate-limiting example => if you're doing a different custom plugin, the only difference is the contents of your following directory: redis-rate-limiting/kong/plugins/redis-rate-limiting
* redis-rate-limiting 
  * kong 
    * plugins 
      * redis-rate-limiting (the stuff in this folder will change depending on the custom plugin you're writing) 
        * daos.lua
        * handler.lua
        * migrations 
          * cassandra.lua
          * postgres.lua
        * policies 
          * cluster.lua
          * init.lua
        * schema.lua
* rockspec file
To check to see if this plugin is called (which will be described in more detail later) in the first line of the self check function in the schema.lua file, type the following
* ngx.log(ngx.STDERR, "Is my custom plugin working")
* note that this portion (the schema.lua file) gets called when the plugin is CREATED (not at runtime)
 
# Creating the Dockerfile
Kong's dockerfile originally looks like the following https://github.com/Mashape/docker-kong/blob/master/Dockerfile => note this is the new 0.11.0 version
In order to create your custom plugin image, the following steps have to happen => note the orange lines in orange are the only lines you're adding to the Dockerfile
Furthermore, your Dockerfile MUST be in the root directory ( take the following example )
* redis-rate-limiting (with all of its contents as shown above)
* Dockerfile

Now vi into the Dockerfile, and start making the following changes
in between the yum install -y wget (etc) line and yum clean all, you have to do more yum functions. These functions are needed so that the Kong container can run functions (like unzip the necessary package) 
* RUN yum install -y zip
* RUN yum install -y unzip
* RUN yum install -y gcc
* RUN yum install -y git
Kong 0.10.3 needs the following after RUN yum clean all
* RUN wget -O /usr/local/bin/dumb-init https://github.com/Yelp/dumb-init/releases/download/v1.1.3/dumb-init_1.1.3_amd64 && \
* chmod +x /usr/local/bin/dumb-init 
  * If this function is not included, the following error will appear
  * standard_init_linux.go:187: exec user process caused "no such file or directory"
 
next you need to copy the necessary files from your local into your Kong container 
* COPY redis-rate-limiting /root/redis-rate-limiting  
  * this puts the custom plugin code you created and the rockspec file into the Kong container in the correct directory structure
* COPY kong.conf /etc/kong/kong.conf 
  * this puts your custom plugin file in local into the Kong container so that the container will recognize that there is a custom plugin
  * note: you have to have a kong.conf file in local that specifies the custom plugin 
  * https://getkong.org/docs/0.11.x/plugin-development/distribution/ to see what to specify
next you need to add a shell script to the Kong container and then run it. This shell script tells Kong that you have a custom plugin, and where the custom plugin is located 
* ADD containerScript.sh / 
  * this script has the following commands which builds a luarocks package that Kong is able to recognize 
    * cd root/redis-rate-limiting && \
    * luarocks make && \
    * luarocks pack redis-rate-limiting 1.0-1 && \
    * luarocks install redis-rate-limiting-1.0-1.all.rock
* RUN chmod +x containerScript.sh 
* RUN /containerScript.sh 
  * runs the script 
 
Now your docker file should be complete for your simple plugin

Check to See if the Simple Custom Plugin Works
* docker build -t kong/cassandra/redis .  (kong/cassandra/redis is the title of my image, you might have named it something different, if it doesn't work try kong as title)
* start Cassandra container (look at Kong's documentation https://getkong.org/install/docker/)
* ./startKong.sh (this is a simple line of code that starts Kong container https://getkong.org/install/docker/ )
* docker ps -a ( Kong should say that it is up and running)
* docker exec -it kong bash
* cd /usr/local/kong/logs
* vi error.lua 
  * If you added the ngx.log line that was specified earlier in the document to schema.lua, then do the following, if not scroll up to add it and then rebuild the image
* create your api and then your redis-rate-limiting plugin (easiest way to do this is through Postman)
* then check to see if the string "is my custom plugin working" in the file 
* If so, your custom plugin works, otherwise, something went wrong
 
You should be able to do any custom plugin with these steps.
 
# Things to Consider When Implementing Your Own Custom Plugin
* when you add new libraries, make sure to specify it in the docker file and copy it to the right location in the docker container
* if you add more files, make sure that the path of your .lua files are specified in your rockspec file 
* be VERY careful when specifying the path of the files (such as handler.lua)
* be VERY careful when putting your addition files (such at any additional .lua files you add)
 
# My Custom Rate Limiting Plugin using Redis Clusters
 
## My Assumptions On the Plugin Schema
The only part of the schema that changed is the config.redis_port and config.redis_host
* config.redis_port and config.redis_host must be equal 
* config.redis_port and config.redis_host must specify ALL the nodes of a WORKING cluster, no more and no less
If any part of these two conditions are not met, as well as the ones specified by the normal rate-limiting-plugin, the response will give back an error.
 
# The Differences Between My Custom Plugin and Kong's Regular Rate Limiting Plugin
 
* The first thing that is different is the Dockerfile, and the scripts I added to run the plugin/redis cluster => I executed the following commands 
  * COPY luacrc16 /luacrc16 
    * this package is needed for the rcluster.lua library
  * COPY rcluster/src/rcluster.lua /usr/local/openresty/lualib/resty/rcluster.lua 
    * this puts the rcluster.lua library in the Kong container which I used with my Redis Clusters
  * ADD clusterScript.sh / 
    * This adds the clusterScript to the Kong container
  * RUN chmod +x clusterScript.sh 
  * RUN /clusterScript.sh 
    * This script executes a crc16.c file and moves it in the necessary location
* Changed code in the /redis-rate-limiting/kong/plugins/redis-rate-limiting/policies/init.lua file 
  * in this file I called initialized a redis cluster variable implementing the rcluster.lua library instead of using the single instance redis variable implementing resty.redis
  * typically redis cluster variable would need to be initialized to be a table with a bunch of host and port mappings 
    * local redis1, err = rcluster:new( {
        server = {
        { host = "10.48.59.173" , port = 7000 } ,
        { host = "10.48.59.173" , port = 7001 } ,
        { host = "10.48.59.173" , port = 7002 } ,
        { host = "10.48.59.173", port = 7003 } ,
        { host = "10.48.59.173", port = 7004 } ,
        { host = "10.48.59.173", port = 7005 } ,
        }     }) 
  * The schema forces the user to enter an array for host/port. thus my code only says 
    * local redis1, err = rcluster:new( {
        server = {
        { host = conf.redis_host , port = conf.redis_port }
        }     })
  * Note host and port are tables of many host/port mappings. Because of this, I also have to change the rcluster.lua library
* Changed code in the rcluster/src/rcluster.lua file 
  * now rcluster.lua takes a table for host and port.
  * My code iterates through the different nodes of the cluster, until it finds a working node
  * Then it runs CLUSTER SLOTS command on that node (https://redis.io/commands/cluster-slots)
  * It outputs the different nodes of the cluster, which I save and return a table of all the necessary information
  * This initializes the variable
* Changed code in the schema.lua 
  * changed the config.redis_host and config.redis_port to be necessary fields that the user mentions
  * config.redis_host and config.redis_port are both arrays that must have an equal amount of entries 
  * Assumed that the Nth index of config.redis_host matches up with the Nth index of config.redis_port
  * Made sure that the number of nodes on the cluster is the same as the number of entries the user specified
  * Made sure that every possible node in the cluster has to be typed correctly by the user
 