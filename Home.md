## Introduction

The DICE Fault Injection tool is a Java based tool desgined to allow the generation of faults within Virtual Machines and a FCO Cloud Provider.

This tool provides a simple, yet effective way to generate faults and test the reducnace and reilbality of applications, Virtual machines across cloud platforms. To access the VM level and issue commands the DICE tools use JSCH (http://www.jcraft.com/jsch/) to SSH to the Virtual Machines. When using any argument that requires VM password or SSHKeypath use "-no" for argument not used. Example command: --stressmem 2 512m ubuntu@111.222.333.444 -no c://SSHKEYS/VMkey.key

To use the benefits of the tool are, the tool will only install the required tools for fault generation on the VMs when required. Thus reducing overall dependencies.
A modular design which allows the addition of tools/faults as the user requires.
 
The following figure illustrates the DICE FTI:

![](https://github.com/dice-project/DICE-Fault-Injection-Tool/blob/master/Fault%20Injection%20Tool%20Diagram%20V2.png)


The work is a part of the [DICE]
project results. 

![European Union](https://github.com/dice-project/DICE-Deployment-Service/raw/master/doc/images/EUFlag.png)


[DICE]: http://www.dice-h2020.eu/
[Horizon 2020]: http://ec.europa.eu/programmes/horizon2020/
