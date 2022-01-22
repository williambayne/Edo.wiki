Here we will setup FFMPEG on the server so that we can automatically encode our videos after they are uploaded.

#Login to your server through SSH and input your credentials. (If you have AWS browser access, that will work too.)

## Step 1
SSH into your instance and as a root user

_sudo su -_

## Step 2
Go to the /usr/local/bin directory (remember that is is spelled "usr." This is important for when we install the Wordpress theme.

_cd /usr/local/bin_

## Step 3
Now that you are inside the /usr/local/bin directory, create an ffmpeg directory and go inside it.

_mkdir ffmpeg && cd ffmpeg_