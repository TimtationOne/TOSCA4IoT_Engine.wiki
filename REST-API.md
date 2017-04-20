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
				IP:""
			},
			{
				ConnectApp:"TISensorTag2OPCUAApp",
				IP:""
			},
			{
				ConnectApp:"OPCUAWeatherDashboardApp",
				IP:""
			}
		]
	}


	{  
		CSAR:"OPCUAServer",  
		Properties:  
		[
			{
				ConnectApp:"OPCUAServerApp",
				IP:"",
				Target_IP:""
			}
		]
	}


	{  
		CSAR:"OPCUAWeatherDashboard",  
		Properties:  
		[
			{
				ConnectApp:"OPCUAWeatherDashboardApp",
				IP:"",
				Target_IP:""
			}
		]
	}


	{  
		CSAR:"TISensorTag2OPCUA",  
		Properties:  
		[
			{
				ConnectApp:"TISensorTag2OPCUAApp",
				IP:"",
				Target_IP:""
			}
		]

	}

# Ask for available CSARs
Description: With this HTTP Request you get the avaible csar and the needed properties as JSON
URL: http://host:port/tosca4iotengine/csar_list  
Method: GET

Example Response:

	{
		csar_list:
		[
			{  
				CSAR:"Weatherstation",  
				Properties:  
				[
					{
						ConnectApp:"OPCUAServerApp",
						IP:""
					},
					{
						ConnectApp:"TISensorTag2OPCUAApp",
						IP:""
					},
					{
						ConnectApp:"OPCUAWeatherDashboardApp",
						IP:""
					}
				]
			},
			{  
				CSAR:"OPCUAServer",  
				Properties:  
				[
					{
						ConnectApp:"OPCUAServerApp",
						IP:"",
						Target_IP:""
					}
				]
			},
			{  
				CSAR:"OPCUAWeatherDashboard",  
				Properties:  
				[
					{
						ConnectApp:"OPCUAWeatherDashboardApp",
						IP:"",
						Target_IP:""
					}
				]
			},
			{  
				CSAR:"TISensorTag2OPCUA",  
				Properties:  
				[
					{
						ConnectApp:"TISensorTag2OPCUAApp",
						IP:"",
						Target_IP:""
					}
				]
			}
		]
	}

