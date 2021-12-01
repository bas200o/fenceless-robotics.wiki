# Updating the Manjaro system
Even though we just installed Manjaro we need to update the OS and packages.  
Manjaro uses pamac to update the system (Arch users can use pacman).  
To update the system open a terminal `f12` 

***

Execute the following command `sudo pamac update`
* `sudo` makes a command execute as root/administrator level allowing changes to the OS
* `pamac` the Manjaro package manager will later be replaced
* `update` the first argument for the pamac command telling the package manager to update the packages

You will be asked for your root password.
After a couple of seconds you will be asked `Apply transaction ? [y/N]` press y and enter.  
The terminal will now list a lot of information in the terminal just sit back and watch.  
If you have issues updating or get extra questions go to the troubleshooting section of the wiki [here](www.example.com).

# Installing packages
The following packages are needed to compile the programs: `base-devel yay`
* `base-devel` Basic development tools like GCC make etc
* `yay` the new package manager with acces to the [AUR](https://wiki.archlinux.org/title/Arch_User_Repository)

Run the following command to install the packages `sudo pamac install base-devel yay`

![pamac install](https://i.imgur.com/cKYXfpP.png)

When the installer asks to enter a selection just hit enter this will install all packages.  
After a couple of seconds you will be asked `Apply transaction ? [y/N]` press y and enter.

# Pre install configuration
Because the SDK's have to be compiled you need at least 32GB of ram.  
If you do not have that much installed you need to make a swap file.

## Making a swap file
Run the following commands  
`sudo fallocate -l 1G /swapfile`  
`sudo chmod 600 /swapfile`  
`sudo mkswap /swapfile`  
`sudo swapon /swapfile`  
`echo '/swapfile swap swap defaults 0 0' | sudo tee -a /etc/fstab`




# Installing realsense
To install the realsense SDK

# Installing ZED



# Installing PCL

