There are two ways to acquire the Mininet emulation environment and the simplest is by downloading the ready-made virtual machine (recommended). The other way is by configuring the virtual environment itself.

### Option 01 - Download the Ready-Made Mininet Environment (recommended)
__________________________________________
The Image of the Mininet virtual machine is available via the link: [Mininet VM](https://github.com/mininet/mininet/releases).

Download the image, click the .ofv image (install Virtual Box previously) and import the image.

On the new installed machine create a new adapter (configuration - network): Adapter 2 - type  _Host-Only Adapter_ .

Go to the next page - [Next page](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki/First-steps-com-o-Mininet).


### Option 02 - Install Mininet from the source code.

Assuming you have already installed a Linux virtual machine, follow the procedures below.

* Download the source code from the repository:
  
   `$ git clone git://github.com/mininet/mininet`

* Access the mininet/directory:
  
    `$ cd mininet`

* List the versions:

'A git tag'

* Select the latest stable version:

   `$ git checkout -b 2.2.2`

* Access the utility directory/:

   `$ cd util`

* Run the file install.sh:

   `$./install.sh -a`

* After installation run the mininet:

'$sudo mn'

If the installation occurred without any errors, the screen below will appear.

![](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/blob/master/imagens/mininet.png)

______________________________________________________________________________
[Home](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki/HOME---English) - [Next page](https://github.com/COGCOMProject/SDN-OpenFlow-Tutorial/wiki/First-Steps-with-MiniNet)


 


