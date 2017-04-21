# Ask for available CSARs
Description: With this HTTP Request you get the avaible csar and the needed properties as JSON.
Value Explanation:  
- Optional: You don't have to send this key value pair for provisiong because there is a standard value already set in the service template
- Mandatory: You have to set this value for provisioning
- X (e.g. OPCUAServerApp): Use exactly this key value pair for provisioning requests  
URL: http://host:port/tosca4iotengine/csar_list  
Method: GET

Example Response:

	{
		"csar_list": [{
				"CSAR": "OPCUAServer",
				"Properties": [{
						"ConnectApp": "Optional",
						"HTTP_Protocol": "Optional",
						"IP": "Mandatory",
						"HTTP_Port": "Optional",
						"Rasp_User": "Optional",
						"Rasp_Password": "Optional"
					}
				]
			}, {
				"CSAR": "OPCUAWeatherDashboard",
				"Properties": [{
						"ConnectApp": "Optional",
						"HTTP_Protocol": "Optional",
						"OPCUA_Port": "Optional",
						"Target_IP": "Mandatory",
						"IP": "Mandatory",
						"HTTP_Port": "Optional",
						"Rasp_User": "Optional",
						"OPCUA_Protocol": "Optional",
						"Rasp_Password": "Optional"
					}
				]
			}, {
				"CSAR": "TISensorTag2OPCUA",
				"Properties": [{
						"ConnectApp": "Optional",
						"HTTP_Protocol": "Optional",
						"OPCUA_Port": "Optional",
						"Target_IP": "Mandatory",
						"IP": "Mandatory",
						"HTTP_Port": "Optional",
						"Rasp_User": "Optional",
						"OPCUA_Protocol": "Optional",
						"Rasp_Password": "Optional"
					}
				]
			}, {
				"CSAR": "Weatherstation",
				"Properties": [{
						"ConnectApp": "OPCUAServerApp",
						"HTTP_Protocol": "Optional",
						"OPCUA_Port": "Optional",
						"Target_IP": "Mandatory",
						"IP": "Mandatory",
						"HTTP_Port": "Optional",
						"Rasp_User": "Optional",
						"OPCUA_Protocol": "Optional",
						"Rasp_Password": "Optional"
					}, {
						"ConnectApp": "OPCUAWeatherDashboardApp",
						"HTTP_Protocol": "Optional",
						"OPCUA_Port": "Optional",
						"Target_IP": "Mandatory",
						"IP": "Mandatory",
						"HTTP_Port": "Optional",
						"Rasp_User": "Optional",
						"OPCUA_Protocol": "Optional",
						"Rasp_Password": "Optional"
					}, {
						"ConnectApp": "TISensorTag2OPCUAApp",
						"HTTP_Protocol": "Optional",
						"OPCUA_Port": "Optional",
						"Target_IP": "Mandatory",
						"IP": "Mandatory",
						"HTTP_Port": "Optional",
						"Rasp_User": "Optional",
						"OPCUA_Protocol": "Optional",
						"Rasp_Password": "Optional"
					}
				]
			}
		]
	}

# Execute CSAR Plan
Description: To start the provisioning of a csar you have to send the name of a available csar and the related properties to the TOSCA4IoT Engine. The ConnectApp is mandatory if you use multiple devices in the csar where the applications (the ConnectApp) are connceted to each others via a "Connects_To" relationship type. It helps the engine distinguish which properties are related to which device stack.
   
URL: http://host:port/tosca4iotengine/startProvisioning  
Method: POST

Example Bodies:

	{  
		CSAR:"Weatherstation",  
		Properties:  
		[
			{
				ConnectApp:"OPCUAServerApp",
				IP:"192.168.1.21"
			},
			{
				ConnectApp:"TISensorTag2OPCUAApp",
				IP:"192.168.1.22"
			},
			{
				ConnectApp:"OPCUAWeatherDashboardApp",
				IP:"192.168.1.23"
			}
		]
	}


	{  
		CSAR:"OPCUAServer",  
		Properties:  
		[
			{
				ConnectApp:"OPCUAServerApp",
				IP:"192.168.1.21",
			}
		]
	}


	{  
		CSAR:"OPCUAWeatherDashboard",  
		Properties:  
		[
			{
				ConnectApp:"OPCUAWeatherDashboardApp",
				IP:"192.168.1.22",
				Target_IP:"192.168.1.21"
			}
		]
	}


	{  
		CSAR:"TISensorTag2OPCUA",  
		Properties:  
		[
			{
				ConnectApp:"TISensorTag2OPCUAApp",
				IP:"192.168.1.23",
				Target_IP:"192.168.1.21"
			}
		]

	}
