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

## OPCUA Server Example Body:
	{
		DeviceAddress:"192.168.1.1",
		OperationSystem:"Raspbian Lite",
		Applications:
		[
			{
				Application:"OPCUAServer",
				ConfigParam:""
			}
		]
	}

## Weathersensor to OPCUA Example Body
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


## OPCUA Weathersensor Dashboard Example Body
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