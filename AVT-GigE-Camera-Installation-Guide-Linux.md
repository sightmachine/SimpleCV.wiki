* [Download the AVT SDK] 
(http://www.alliedvisiontec.com/fileadmin/content/PDF/Software/Prosilica_software/Prosilica_SDK/AVT_GigE_SDK_Linux.tgz)

* Extract the AVT SDK 
```
tar -xvf AVT_GigE_SDK_Linux.tgz)
```

* Copy the needed include files and libraries to somewhere the compiler can find them:
```
cd AVT\ GigE\ SDK/inc-pc
sudo cp * /usr/local/include/
```
* Next you need to choose the libraries that appropriate for your system (e.g. x86, x64, arm etc.)
```
cd ../lib-pc/[x86, x64]/4.4
sudo cp * /usr/local/lib/
cd ../../../bin-pc/[x86, x64]
sudo cp *.so /usr/local/lib/
```
You may need to edit your /etc/ld.so.conf to include /usr/local/lib if it doesn't do so already. Fire up your favorite text editor on /etc/ld.so.conf.  E.g.
```
sudo emacs /etc/ld.so.conf &
```
Now do the following so that the OS knows about the new library files and can decode them
``` 
sudo ldconfig
sudo apt-get install libjpeg62
```

* Now to get the Prosilica GiG-E Camera on the network the camera interface has to be configured. Please open System/Preferences/Network Configuration and edit the configuration of the interface where the camera is connected to. On the first tab Wired you have to set the MTU to 9000, and at the third tab IPv4 Settings you have to set the Method to manual, the Address to 169.254.1.1, the Mask to 16 and the Gateway to 169.254.1.2.


* Test the installation with the AVT Viewer. At this stage the system has the PvAPI sdk installed so that the compiler and linker can find everything, but we cannot yet build the example viewer application.
Building the SampleViewer application:
Get the prerequesites of the sample viewer app.
```
sudo apt-get install  libwxbase2.8-dev libwxgtk2.8-dev
```
Change to the sdk directory, we're going to build the sample viewer app:
```
cd ~/AVT\ GigE\ SDK/examples
./Viewer
```

* Fire up SimpleCV
```
SimpleCV 1:> cam = AVTCamera()
SimpleCV 2:> cam.getImage().show()
```
If everything worked correctly.

* If you see an error saying :

For some reason some Linux systems don't like to look in /usr/local/lib for shared library files. What we can do to fix this is add it to your LD_LIBRARY_PATH environment variable. Try doing the following:
```
export LD_LIBRARY_PATH=/usr/local/lib
```