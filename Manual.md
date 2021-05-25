# MobSOS Success Modeling Manual

In this manual, we describe how to get started with MobSOS Success Modeling. You will learn how to monitor a service or/and a node. For this manual we use the [las2peer-ShortMessage-Service](https://github.com/rwth-acis/las2peer-ShortMessage-Service).

# 1. Get Started

There are a few requirements for running the MobSOS Success Modeling service:

- Running setup of the [MobSOS Data Processing](https://github.com/rwth-acis/mobsos-data-processing).  
  **Note:** If your Web connector is running at a location other than [http://localhost:8080/](http://localhost:8080/), adjust the URLs accordingly throughout the files in the frontend folder.
- las2peer node (with a [service](https://github.com/rwth-acis/las2peer-Template-Project))
- [Optional] [Enable login via OpenID Connect](https://github.com/rwth-acis/mobsos-success-modeling/wiki/OpenID-Connect)

# 2. Evaluate Monitored Data

The collected data by the MobSOS Data Processing can be evaluated by a success model. The success models are formalized in XML. A success model consists of the six MobSOS dimensions:

1. **System Quality**: _How well does the technology work?_
2. **Information Quality** : _How accurate and complete is the presented information?_
3. **Use**: _How is the application used?_
4. **User Satisfaction**: _How do users feel about the application?_
5. **Individual Impact**: _How does the application affect users? What are the long term benefits of using this application?_
6. **Community Impact**: _How is this application affecting the community as a whole?_

Each _dimension_ contains success _factors_. Each success _factor_ contains success _measures_. You have to think about different _measures_ and _factors_ and how they will fit into those _dimensions_.
Note that success _measures_ should only be added under success _factors_ and not _dimensions_ directly.

## 2.1 Success Model

You can find examples of success models in the [success model folder](../blob/master/success_models). The success model formalizes the success of an application , a Service, or a whole community.

Template of a success model:

```xml
<SuccessModel name="Name of your success model" service="your.service.name@version">
    <dimension name="System Quality">
        <factor name="Your awesome factor name">
            <!-- List your measures here -->
        </factor>
    </dimension>

    <dimension name="Information Quality">
        <factor name="Another awesome factor name">
            <!-- List your measures here -->
        </factor>
    </dimension>

    <dimension name="Use">
        <factor name="A third success factor name">
            <!-- List your measures here -->
        </factor>
    </dimension>

    <!-- Dimensions can be empty too -->
    <dimension name="User Satisfaction"/>


    <dimension name="Individual Impact"/>

    <dimension name="Community Impact">
         <!-- Multiple factors can be added to one dimension -->
        <factor name="Another one">
        </factor>
        <factor name="And another one">
        </factor>
    </dimension>
</SuccessModel>
```

Once you found suitable factors for a dimension, you can define measurements for them.

```xml
 <factor name="Factorname">
    <measure name="Your first measurement"/>
    <measure name="Your second measurement"/>
     <!-- Multiple measures can be added to one factor -->
 </factor>
```

## 2.2 Measure Catalog

After you have defined the factors and the measures you need to define SQL statements for those measures. The measure catalog is a collection on measures.
Example of a success measure:

```xml
<measure name="Your measurement name">
     <!-- The measurement name should reflect the one used in the success model-->
    <query name="count the number of messages X">
        SELECT COUNT(*) as number FROM MESSAGE
        WHERE EVENT =  'SERVICE_CUSTOM_MESSAGE_X' AND SOURCE_AGENT = '$SERVICE$'
    </query>
    <visualization type="Value"/>
</measure>
```

A measure always contains the following information:

1. An attribute name which is the name of the measure (, which also serves as a unique identifier, so make sure to select unique measure names)
2. A query element which contains an query for a database. This query gathers all information that will be needed for the evaluation. Every database type needs its own statements. You can find the catalog files in the [etc](../blob/master/etc) folder.
3. A visualization element, which describes how the data from the query result will be visualized. Visualization elements contain the type attribute which defines the Visualization type.

### 2.2.1 Visualization Types

Currently there are three different visualization types:

- Value
- Chart
- KPI

### 2.2.2 Value

A value measure returns exactly one value as the result of the measure.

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

### 2.2.3 KPI - Key Performance Indicator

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

To see the actual visualizations a fronted like the [Evaluation Center](https://github.com/rwth-acis/mobsos-evaluation-center) and a backend, like the [Query Visualization Service](https://github.com/rwth-acis/mobsos-query-visualization) are required.

### 2.2.4 Chart

A chart measure contains a query and additional visualization information to visualize the queries result as a Google Chart. Currently, the service supports Bar Charts, Line Charts, Pie Charts, Radar Charts and Annotated Timeline Charts. When formulating a measure, you have to take care that the result of the query provides valid input data for the chosen chart.
Generally, each row of your query _ResultSet_ will represent one data point in the chart.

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

#### 2.2.4.1 Pie Chart

To use a Pie Chart as your visualization use **PieChart** as a _chartType_. Your query should be structured in a way so that the first column type is a _string_. This will represent the label of the slice of the pie.
The second column type should be a number. It represent how big the slice of the pie will be. Thus it should generally be an aggregated COUNT(\*) value for a grouped row.

More information can be found on [Google Documentation](https://developers.google.com/chart/interactive/docs/gallery/piechart)

#### 2.2.4.2 Bar Chart

To use a Bar Chart as your visualization use **BarChart** as a _chartType_.
The first column is the label on the y-Axis of the Chart. The second column determines the height/length of the bar and should therefore be of type _number_.

You can display bars with multiple labels in one Line Chart. To do so, add more columns to your query. Each column will have its own label in the bar chart.

More information can be found on [Google Documentation](https://developers.google.com/chart/interactive/docs/gallery/barchart)

#### 2.2.4.3 Line Chart

To use a Line Chart as your visualization use **LineChart** as a _chartType_.
The first column is the label on the x-Axis of the Chart. Line Charts generally describe the evaluation of a value over time. Thus a good column type for the first column should be a _Date_ or _timestamp_. Depending on the type of the first column, values will either be drawn as discrete or continuous labels.
Discrete labels, as it is the case with _strings_, will be spaced evenly on the chart. Continuous labels such as _dates_ will be positioned according to their domain value and the labels will be autogenerated ([Learn more](https://developers.google.com/chart/interactive/docs/customizing_axes#Discrete_vs_Continuous)).

The second column represent the y-value on the chart and should thus be of type _number_.
You can display multiple lines in one Line Chart. You can add further columns to your query. The _n-th_ column will be treated as the _n-th_ line on the chart

More information can be found on [Google Documentation](https://developers.google.com/chart/interactive/docs/gallery/barchart)

To prevent weird chart labeling, (A _COUNT(\*)_ label is not very intuitive to most users) use [column aliases](https://www.w3schools.com/sql/sql_alias.asp).

## 2.3 Making sure to get the right data

If you are using the MobSOS DataProcessing service, chances are high that the monitored data will be stored in the **LAS2PEERMON** database under the **MESSAGE** table. A monitoring message has the following columns:

```sql
ID INT,
EVENT VARCHAR(255),
TIME_STAMP TIMESTAMP,
SOURCE_NODE VARCHAR(255),
SOURCE_AGENT CHAR(32),
DESTINATION_NODE VARCHAR(255),
DESTINATION_AGENT CHAR(32),
REMARKS json,
```

What you will be focussing on are the _EVENT_, _SOURCE_AGENT_ and _REMARKS_ columns
The _EVENT_ describes the type of monitoring message. All types of events are listed [here](https://github.com/rwth-acis/las2peer/blob/master/core/src/main/java/i5/las2peer/api/logging/MonitoringEvent.java). In your case, you will most likely be interested in the _SERVICE_CUSTOM_MESSAGE_X_ and _SERVICE_CUSTOM_ERROR_X_, X being between 1 and 99, events. Those represent the types of event messages which you as a developer should use in your code.

The _SOURCE_AGENT_ column contains the Agent id of the service from which the event came from. In your case you should use the **$SERVICE$** wildcard.
Each community has at most one Measure Catalog. However multiple success models might exist in a community which all share the same measure catalog. Thus, by using **$SERVICE$** as a wildcard, you can reuse measures on multiple success models.
The success modeling service replaces it in the query ate runtime for each service.

The REMARKS column finally holds all the information which you monitored in your service as _JSON_.
If you did not provide a valid JSON string as an argument when initially monitoring the event, then it will not be parsed correctly and your argument will instead be saved under the _msg_ key in JSON.
