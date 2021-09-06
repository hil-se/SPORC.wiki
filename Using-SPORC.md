# Mail Research Computing    
* Mail rc-help@rit.edu and mention you are joining Dr. Zhe Yu’s team (project: hil-se)
* They will send a ticket and give access.
* To use SPORC from Windows: Install PuTTY
* For help, join their slack channel: https://rit.enterprise.slack.com/?redir=%2Fr-t1326465821221%3Fredir%3D%252Fmessages

# Using from MAC/Linux
* Open the terminal application. On Linux search for terminal or find it on your application dashboard. 
* On the command line run: ssh RITusername@sporcsubmit.rc.rit.edu      
* On your first time connecting, your will be asked to recognize the authenticity of the host. Click yes.      
* Enter your RIT password and now your are connected.

# Terminal
Through the terminal you will do most of the work for your research with Research Computing, including creating and editing files, loading software, and running jobs. If you have never used a terminal before, start by learning some Basic Unix Commands and how to use a Text Editor.

# Transferring Files
Linux and Mac users have a built-in command for transferring files over SSH, but there are applications available for every platform to do the same thing. RC currently provides documentation for using FileZilla

# Loading Packages
## Spack Find
Use $ spack find py-(package_name) to find the package/dependency name. And add 
## Spack Load
Spack greatly simplifies handling dependencies. The loading of a package with the spack load command will also load all of the packages dependencies. The spack load command uses the syntax:  $ spack load packagename






