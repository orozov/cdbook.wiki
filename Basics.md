Infrastructure Tools
- Virtual Box 
- Vagrant [Download](http://www.vagrantup.com/downloads) and 
[Documentation](http://docs.vagrantup.com/v2/)

    - Vagrant provides easy to configure, reproducible, and portable work environments built on top of industry-standard technology and controlled by a single consistent workflow to help maximize the productivity and flexibility of you and your team.

    - To achieve its magic, Vagrant stands on the shoulders of giants. Machines are provisioned on top of VirtualBox, VMware, AWS, or any other provider. Then, industry-standard provisioning tools such as shell scripts, Chef, or Puppet, can be used to automatically install and configure software on the machine.


- Chef
- Puppet
- Docker [Documentation](http://docs.docker.com/mac)
    
    Because Docker relies on Linux-specific features, you can’t run Docker natively in OS X. Instead, you must install the Boot2Docker application. The application installs a VirtualBox Virtual Machine (VM), Docker itself, and the Boot2Docker management tool. These three things allow you to run Docker on Mac OS X.

- Boot2Docker for Mac OS X v1.7.0
    - Quick-Start: Run Boot2Docker (located in Applications), which will open a terminal window. Then, start a test container with: docker run hello-world
    - To save and share container images, automate workflows, and more sign-up for a free Docker Hub account.
    - You can upgrade your existing Boot2Docker VM without data loss by running:  boot2docker upgrade
    - The docker and boot2docker binaries will be installed to /usr/local/bin, and can then be run from your Terminal.  For further information, please see the [Docker OS X installation documentation](http://docs.docker.com/mac).