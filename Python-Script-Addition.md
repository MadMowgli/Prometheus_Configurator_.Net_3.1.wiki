# Python Script Addition

![Python_Script_Addition](https://user-images.githubusercontent.com/45829573/155552386-83c52706-9b5e-473f-9003-df0f83c34c3e.png)

## What is the Python Script Addition
The Python Script Addition consists of a simple Python 2.7 (yes - 2.7, sorry) script. The purpose of this script is to get deployed on your dedicated Prometheus server. This will be the case in most business environments. The Blazor Prometheus Configurator of this repository will host the Prometheus configuration, using an API endpoint. The Python script of this addition then repeatedly checks for file changes using the MD5 checksum of both the content of the currently used config file and the one hosted on Blazor. If a change is detected, it will download the file, create a local backup copy of the currently used configuration and put the new one in place.
