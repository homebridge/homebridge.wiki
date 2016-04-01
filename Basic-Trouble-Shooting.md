The first thing you may be asking is where is my /persist folder to reset the pairing information. The location is the same on all platforms ~/.homebridge/persist
i.e .homebridge in the users home folder.
Mac OS X hides folders and files that start with a "." So to delete the file from terminal commandline use the below commands: `cd ~/.homebridge
rm -rf persist`. If you prefer using a gui to access the files use `open ~/.homebridge`.
   
If you want to run Homebridge in full debug mode run `DEBUG=* homebridge -D`