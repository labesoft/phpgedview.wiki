# Welcome to the phpgedview wiki for Raspberry Pi!

For the initial installation here is how to do it (as decribed at issue [#5](https://github.com/labesoft/phpgedview/issues/5)):

## Install Ubuntu with Raspberry Pi Imager

![image](https://user-images.githubusercontent.com/11091581/110369255-213abc80-8018-11eb-8381-ca7f07ff52d8.png)
![image](https://user-images.githubusercontent.com/11091581/110369717-c6ee2b80-8018-11eb-8a81-79e47debbf8b.png)

... then insert the sd card in the target Raspberry Pi and turn it on (with eth0 plugged in).

## Install/Configure the LAMP stack

We have to run the init_config.sh script, but before all ssh to raspi and change password

```
ssh ubuntu@<raspi_ipaddress>
#new password: ubuntuadmin
```

Then (from a Linux local machine, in a git folder, run):

```
git clone https://github.com/labesoft/phpgedview
cd phpgedview
ssh ubuntu@<raspi_ipaddress> 'sudo su; bash -s' < init_config.sh
```