# MobSOS Success Modeling Manual

In this manual, we describe how to get started with MobSOS Success Modeling. You will learn how to monitor a service or/and a node. For this manual we use the [las2peer-ShortMessage-Service](https://github.com/rwth-acis/las2peer-ShortMessage-Service). 

# 1. Get Started
There are a few requirements for running the MobSOS Success Modeling service:

* Running setup of the [MobSOS Data Processing](https://github.com/rwth-acis/mobsos-data-processing).  
**Note:** If your Web connector is running at a location other than [http://localhost:8080/](http://localhost:8080/), adjust the URLs accordingly throughout the files in the frontend folder.
* las2peer node (with a [service](https://github.com/rwth-acis/las2peer-Template-Project))
* [Optional] [Enable login via OpenID Connect](https://github.com/rwth-acis/mobsos-success-modeling/wiki/OpenID-Connect)

# 2. Evaluate Monitored Data
The collected data by the MobSOS Data Processing can be evaluated by a success model. A success model consists of six different dimensions:

1. **System Quality**
2. **Information Quality**
3. **Use**
4. **User Satisfaction**
5. **Individual Impact**
6. **Community Impact**

You have to think about different measurements which will fit to those categories. 

## 2.1 Success Model
You can find examples of success models in the [success model folder](../blob/master/success_models). 

Template of a success model: 
```xml
<SuccessModel name="Name of your success model" service="your.service.name@version">
    <dimension name="System Quality">
        <factor name="No Factors or Measures yet">
        </factor>
    </dimension>

    <dimension name="Information Quality">
        <factor name="No Factors or Measures yet">
        </factor>
    </dimension>

    <dimension name="Use">
        <factor name="No Factors or Measures yet">
        </factor>
    </dimension>

    <dimension name="User Satisfaction">
        <factor name="No Factors or Measures yet">
        </factor>
    </dimension>

    <dimension name="Individual Impact">
        <factor name="No Factors or Measures yet">
        </factor>
    </dimension>

    <dimension name="Community Impact">
        <factor name="No Factors or Measures yet">
        </factor>
    </dimension>
</SuccessModel>
```
If you have a factor for a dimension you can define a measurement
```xml
 <factor name="Factorname">
    <measure name="Your measurement"/>
 </factor>
```
## 2.2 Measurement Catalog
After you have defined the factors and the measures you need to define SQL statements for those measures. Every database type needs its own statements. You can find the catalog files in the [etc](../blob/master/etc) folder.

At the end of the file you can add your SQL statements:
```xml
<measure name="Your measurement">
    <query name="countOfMessageX">
        SELECT COUNT(*) as number FROM monitoringTable.MESSAGE
        WHERE EVENT =  'SERVICE_CUSTOM_MESSAGE_X' AND SOURCE_AGENT = '$SERVICE$'
    </query>
    <visualization type="KPI">
        <operand name="countOfMessageX" index="0"/>
    </visualization>
</measure>
```
### 2.3.1 Visualization Types
Currently there are three different visualization types:
* Value
* Chart
* KPI

### 2.3.2 Value
A value measure is a query that returns exactly one value as the result of the measure. 

Example:
```xml
<measure name="Service Registrations">
    <query name="RegisteredServices">
        SELECT COUNT(*) FROM LAS2PEERMON.MESSAGE WHERE EVENT = ’AGENT_REGISTERED’ AND
            REMARKS=’ServiceAgent’ AND SOURCE_NODE = ’$NODE$’
    </query>
    <visualization type="Value"/>
</measure>
```

### 2.3.3 Chart
A chart measure contains a query and additional visualization information to visualize the queries result as a Google Chart. Currently, the Provision Service supports Bar Charts, Line Charts, Pie Charts, Radar Charts and Annotated Timeline Charts. When formulating a measure, the developer has to take care that the result of the query pro- vides valid input data for the chosen chart.

Example:
```xml
<measure name="Created Public Chatrooms">
    <query name="PublicChatrooms">
        SELECT TIME_STAMP AS Time,
        COUNT(*) AS "Public Chatrooms" FROM LAS2PEERMON.MESSAGE WHERE
        EVENT = ’SERVICE_CUSTOM_MESSAGE_4’
        AND SOURCE_AGENT = ’$SERVICE$’
        GROUP BY Time
    </query>
    <visualization type="Chart">
        <chartType>BarChart</chartType>
        <nodeId>PublicChatroomsChart</nodeId>
        <title>Created Public Chatrooms</title>
        <height>300</height>
        <width>100%</width>
    </visualization>
</measure>
```


### 2.3.4 KPI - Key Performance Indicator
A KPI measure contains an arbitrary number of queries and information on how to calculate the KPI.

Example: 
```xml
<measure name="Successful Agent Uploads Ratio">
    <query name="AgentUploadStarted">
        SELECT COUNT(*) FROM LAS2PEERMON.MESSAGE WHERE EVENT = ’AGENT_UPLOAD_STARTED’ AND
            SOURCE_NODE = ’$NODE$’
    </query>
    <query name="AgentUploadSuccess">
        SELECT COUNT(*) FROM LAS2PEERMON.MESSAGE WHERE EVENT = ’AGENT_UPLOAD_SUCCESS’ AND
            SOURCE_NODE = ’$NODE$’
    </query>
    <visualization type="KPI">
    <operand name="AgentUploadSuccess" index="0"/>
        <operator name="/" index="1"/>
        <operand name="AgentUploadStarted" index="2"/>
    </visualization>
</measure>
```