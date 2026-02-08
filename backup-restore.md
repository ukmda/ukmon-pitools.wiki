# Backing up and Restoring Config
##  Why do i need to back up?
SD cards don't last forever, and if there's a power cut the card can even be corrupted. So its advisable to take a backup of a few key files.

## What files should I back up?
The following files should be backed up: 
* platepar_cmn2010.cal, mask.bmp and the hidden .config file from $HOME/source/RMS
* the entire contents of the hidden folder $HOME/.ssh. 
* ukmon.ini from $HOME/source/ukmon-pitools

Note: depending on the exact build, $HOME may correspond to /home/pi or to /home/rms. You should be able to just use $HOME.

To back these up, insert a USB memory stick into the Pi and it will appear as a new disk. Copy the files over and keep the stick somewhere safe. Alternatively you can use file transfer tools to back them up to your PC. 

## Cant I Just Copy the Card?
Not really, for three reasons:
* Firstly, if the card is misbehaving, then a copy will contain the same damaged files and errors. 
* Secondly, the expanded filesystem is at least 128GB in size. Cloning it will take many hours and require 150-300GB diskspace. 
* Finally, and crucially, unfortunately SD card makers do not all agree what 1GB means. Some manufacturers use decimal megabytes (1GB = 1000 MB), others use binary Megs (1GB = 1024MB), or decimal Kb, or full decimal bytes (sometimes written GiB rather than GB) Weirdly, some cards are even just a few tens of bytes smaller than others, and quality control issues mean that sometimes, the same make of card may be a different size between batches because any bad blocks just get skipped. So its possible to have a 1GB card that is 999,999,999 bytes long. 
* All this means that you *might* be able to copy one card to another, but then again it might fail at the last second, or appear to succeed but actually fail.  
* I've even had one card which, when it reached the end of available space started overwriting from the beginning, deleting the data that was already there. 

## Restoring the SD card
The easiest way to do this is to download the latest image linked 
[here](ukmon-general#how-do-i-install-the-ukmon-tools), burn it to a new card.

Then boot the Pi with the new card and with a monitor or TV, keyboard and mouse attached. Let RMS run through its complete initialisation process, but don't send any SSH keys to anyone. Once RMS has completely finished installing, you can restore the files back off your backup USB stick. Make sure that the files in the .ssh folder have the correct permissions - see next section - and RMS should now be ready. Reboot to check its
all worked. 

## My card died, how do i restore it?
* Download the latest RMS image as explained [here](ukmon-general#how-do-i-install-the-ukmon-tools).
* Install this as normal, and go through the complete installation process for RMS but DO NOT send the key file to Denis Vida. 
* Go through the ukmon-pitools installation procedure but do not send the keyfile to Mark McIntyre.
* Restore the platepar mask and config file from your backup.
* Edit the config file, find the external_script_path setting and replace `/home/pi` with `/home/rms`
* restore the ukmon.ini file from your backup. 
* restore the contents of $HOME/.ssh. 
* Set permissions on the key files. To do this, open a terminal window and type
<blockquote>chmod 0600 $HOME/.ssh/id_rsa $HOME/.ssh/ukmon</blockquote>
<blockquote>chmod 0644 $HOME/.ssh/id_rsa.pub $HOME/.ssh/ukmon.pub</blockquote>
This will recover your key files and re-enable connections to GMN and UKMON.  


