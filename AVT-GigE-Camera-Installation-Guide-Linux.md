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
sudo ldconfig
sudo apt-get install libjpeg62
```

* Now to get the Prosilica GiG-E Camera on the network the camera interface has to be configured. Please open System/Preferences/Network Configuration and edit the configuration of the interface where the camera is connected to. On the first tab Wired you have to set the MTU to 9000, and at the third tab IPv4 Settings you have to set the Method to manual, the Address to 169.254.1.1, the Mask to 16 and the Gateway to 169.254.1.2.