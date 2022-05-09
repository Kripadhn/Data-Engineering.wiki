0. Overview
1. Azure Stream Analytics Stream Data Input
2. Azure Stream Analytics Reference Data Input
3. Demo Sending Events to Azure Event Hubs in .NET
4. Demo Configuring Event Hubs Input for Azure Stream Analytics



## ** 1. Azure Stream Analytics Stream Data Input**

 ![image](https://user-images.githubusercontent.com/51108253/167444151-39005dc6-513c-45dc-b2ba-b0fa89d972f2.png)

**Services to provide data inputs:**
1. Azure Event hubs
2. Azure IOT Hub
3. Azure Blob Storage


![Data Stream Inputs](https://user-images.githubusercontent.com/51108253/167446324-3b1e83ba-dac7-45b1-814a-0584cdcc278a.png)


![Data Stream Inputs-Use Cases](https://user-images.githubusercontent.com/51108253/167446860-87c37b87-2c97-4965-afd5-fb8da3e0e970.png)


## ** 2. Reference Data inputs:**


![Reference Data Inputs](https://user-images.githubusercontent.com/51108253/167447413-c84c34c8-5396-4ddf-a768-f1237a1063d1.png)

**Use Cases: **

![Reference Data Inputs- Use Cases](https://user-images.githubusercontent.com/51108253/167453482-71bfc1cb-57b8-4119-8a12-cb7bd463dd04.png)



**## New Stream Analytics Job**

![New Stream Analytics Job](https://user-images.githubusercontent.com/51108253/167452630-39569760-da80-4c10-9fdf-067219837c1e.png)


## ** 3. Demo Sending Events to Azure Event Hubs in .NET:**

* Create Event Hub instance
* Create Credential ( for client application to connect to Event Hub Namespace and send events to it)
* Under settings -> Shared Access policies -> Add Policy -> Check send and listen -> Click on TemperatureData named policy 
* From application -> Get Microsoft.Azure.EventHubs standard client library from Nuget Installed tab
* Paste Connection string with EndPoint and SharedKey to application ConnectionString variables


## ** 3. Demo Event hubs input for Azure Stream Analytics:**
