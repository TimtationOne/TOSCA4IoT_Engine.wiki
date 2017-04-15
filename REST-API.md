# REST API

URL: http://ip:port/IoTProvisioning/execute

Body:  

	{
		DeviceAddress:"",
		OperationSystem:"",
		Applications:
		[
			{
				Application:"",
				ConfigParam:""
			}
		]
	}

The value for "OperationSystem" complies to the "os_name" value of <http://downloads.raspberrypi.org/os_list_v3.json>

## Body OPCUA Server:
	{
		DeviceAddress:"192.168.1.2",
		OperationSystem:"Raspbian Lite",
		Applications:
		[
			{
				Application:"OPCUAServer",
				ConfigParam:""
			}
		]
	}

## Body Weathersensor to OPCUA
	{
		DeviceAddress:"192.168.1.2",
		OperationSystem:"Raspbian Lite",
		Applications:
		[
			{
				Application:"OPCUAClient",
				ConfigParam:""
			},
			{
				Application:"TISensorTag2OPCUA",
				ConfigParam:"opc.tcp://192.168.1.1:4840"
			}
		]
	}


## Body OPCUA Weathersensor Dashboard
	{  
		DeviceAddress:"192.168.1.3",  
		OperationSystem:"Raspbian with PIXEL",  
		Applications:  
		[
			{
				Application:"OPCUAClient",
				ConfigParam:""
			},
			{
				Application:"OPCUAWeatherDashboard",
				ConfigParam:"opc.tcp://192.168.1.1:4840"
			}
		]
	}