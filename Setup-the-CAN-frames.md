You can setup until five CAN frames with their respective SMS command. A CAN frame is composed by the frame ID, the DLC (data length) and its data (bytes). 

Below you can see an example of CAN frames configuration:

<p align="center">
  <img src="https://www.semecayounexploit.com/CBM-THEBICHO/cbm-canframes-setup.png" />
</p>

In this case, for example, if you send the command "LAON" to The Bicho, it will start injecting the first CAN frame defined.

After you have defined all CAN frames you want to inject, you can [Setup the Tel-Number filter](https://github.com/UnaPibaGeek/CBM/wiki/Tel-Number-filter) and finally [Write The Bicho memory](https://github.com/UnaPibaGeek/CBM/wiki/Write-The-Bicho-memory).