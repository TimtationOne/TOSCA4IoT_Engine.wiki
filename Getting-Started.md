For setting up the TOSCA4IoT Engine, install a Java Application Server like Wildfly 10.1.0 on Linux machine.
After that create the following folder structures:
- /opt/tosca4iotengine <-- Place the log4j file here
- /opt/tosca4iotengine/csars <-- Unpack your csars here
- /opt/tosca4iotengine/csars/Service_Template_X <-- Folder of service template files from Service_Template_X
  
When you have the deployed the tosca4iotengine.war (e.g. copy it to /opt/wildlfly/standalone/deployments) and started up the application server, the tosca4iot engine should be ready for use.
  
For using the existing Service Templates you need to install a minimal image on the Raspberry Pi.  
Please refer to [NOOBS4IoT](https://github.com/steilerDev/NOOBS4IoT) for the installation of the minimal Image.