URL: http://ip:port/IoTProvisioning/execute

Body:  

	{
		DeviceInfo:
		{
			IP:"",
			User:"",
			Password:""
		},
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

# OPC UA Server Example Body:
	{
		DeviceInfo:
		{
			IP:"192.168.1.1",
			User:"pi",
			Password:"raspberry"
		},
		OperationSystem:"Raspbian Lite",
		Applications:
		[
			{
				Application:"OPCUAServer",
				ConfigParam:""
			}
		]
	}

# Weathersensor to OPC UA Example Body
	{
		DeviceInfo:
		{
			IP:"192.168.1.2",
			User:"pi",
			Password:"raspberry"
		},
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


# OPC UA Weathersensor Dashboard Example Body
	{  
		DeviceInfo:
		{
			IP:"192.168.1.3",
			User:"pi",
			Password:"raspberry"
		},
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