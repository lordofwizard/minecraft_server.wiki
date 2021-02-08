## Starting the Gcloud shell
* Go to ```https://console.cloud.google.com```
* Log in 
* Start a Google Cloud Shell 
## Installation
This is the installation wiki
* First Clone The repository in your Gcloud Shell server
```
git clone https://github.com/lordofwizard/minecraft_server
```  
* Then cd into the Server Directory
``` 
cd minecraft_server 
```  
* Make Every .sh File Executable 
``` 
chmod +x *.sh
```
* To install the server 
``` 
./install.sh
```
When it says input your NGROK authtoken Go to this website
``` https://dashboard.ngrok.com/auth/your-authtoken ``` 
Log-In then copy the Authtoken For Example 
```
JAgjaj1pij5ljaijfjp_kajgijakoijl
```  
(Don't Use this one it's just random typing) and paste it there

* To Download the latest Minecraft Server jar go to the following Official Link
```
https://www.minecraft.net/en-us/download/server
```
* Copy the minecraft_*version*.jar url and paste when it says to paste the URL

###  AND YOU ARE DONE


## Starting The Server
* Check if you are in the minecraft_server directory is must look something like this
```
your_username@cloudshell:~/minecraftserver 
```
* To start the server you have to run the follow script with the following command 
```
./startserver.sh
```  
* To check the running Screen Sections and to confirm those you can do the following command
```
screen -ls
```
* To connect to a session you can do the following command
```
screen -r **server*
```
* **condition* the presented condition is for live sections which must be (ngrok or server)
* To stop the server do the following command

```
./stop.sh
```

* Now edit the eula.txt file
* Do server.properties OnlineMode = false if you are using a 3rd party launcher for example Tlauncher or something else if you don't want the authentication with the microsoft/mojang.

Everything else such as Latest.Logs and The world will be in the server folder that we created earlier with the install.sh script
