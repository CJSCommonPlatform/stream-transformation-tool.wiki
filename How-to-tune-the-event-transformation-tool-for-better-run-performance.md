# Tool performance tuning 

## Steps before running the tool for actual stream transformation 
Tool running performance during a test depends on the correct values of the following 3 settings 
- Thread pool min/max settings for the managed executor service (standalone-ds.xml)
- Connection pool min/max settings for the Event store data source (standalone-ds.xml)
- JVM memory settings (pom.xml)

It is highly recommended to find the optimal settings for memory, thread pool max/min size, database source connection pool before running the actual run of the tool for stream transformation

## How to run the tuning tests
1. Checkout the stream-transformation-tool Project from Github
2. Run mvn clean install 
3. Generate Test data by running the performance test to just generate required data
4. Export Test data from the DB tables event_log and event_stream
5. Import Test Data into the DB tables event_log and event_stream
4. Change settings for better performance
5. Run the performance test

The test objective is to get an optimal settings which gives the best running times for the same number of test events 

### Generate Test Data
Make sure there is a Database called frameworkeventstore is available with username as framework and password framework  as defined in standalone-ds.xml. The test uses JDBC to run the event data generation and transformation
Note: standalone-ds.xml is present in stream-transformation-tool/stream-transformation-test/stream-transformation-performance-test/src/resources

```xml
 <xa-datasource jndi-name="java:/app/event-tool/DS.eventstore"
                               pool-name="DS.event-tool.eventstore" enabled="true" spy="true"
                               statistics-enabled="true" use-java-context="true" use-ccm="true">
                    <driver>postgres</driver>
                    <xa-datasource-property name="ServerName">localhost</xa-datasource-property>
                    <xa-datasource-property name="PortNumber">5432</xa-datasource-property>
                    <xa-datasource-property name="DatabaseName">frameworkeventstore
                    </xa-datasource-property>
                    <xa-datasource-property name="ApplicationName">replay-tool
                    </xa-datasource-property>
                    <xa-datasource-property name="CurrentSchema">public</xa-datasource-property>
                    <xa-datasource-property name="LogLevel">0</xa-datasource-property>
                    <xa-pool>
                        <min-pool-size>1</min-pool-size>
                        <initial-pool-size>30</initial-pool-size>
                        <max-pool-size>50</max-pool-size>
                        <allow-multiple-users>true</allow-multiple-users>
                    </xa-pool>
                    <timeout>
                        <xa-resource-timeout>100</xa-resource-timeout>
                    </timeout>
                    <transaction-isolation>TRANSACTION_READ_COMMITTED</transaction-isolation>
                    <statement>
                        <track-statements>true</track-statements>
                    </statement>
                    <security>
                        <user-name>framework</user-name>
                        <password>framework</password>
                    </security>
                    <validation>
                        <exception-sorter
                                class-name="org.jboss.jca.adapters.jdbc.extensions.postgres.PostgreSQLExceptionSorter"/>
                        <valid-connection-checker
                                class-name="org.jboss.jca.adapters.jdbc.extensions.postgres.PostgreSQLValidConnectionChecker"/>
                    </validation>
                </xa-datasource>
```


## Tune various required settings for better run performance

### How to tune Thread pool min and max parameters 
```xml
          <managed-executor-service
             name="event-tool"
             jndi-name="java:jboss/ee/concurrency/executor/default"
             context-service="default"
             thread-factory="default"
             hung-task-threshold="60000"
             core-threads="28"
             max-threads="35"
             keepalive-time="5000"
             queue-length="1000000"
             reject-policy="RETRY_ABORT"/>
          </managed-executor-services>
```

## How to tune connection pool size min and max parameters 
```xml
        <xa-pool>
            <min-pool-size>1</min-pool-size>
            <initial-pool-size>30</initial-pool-size>
            <max-pool-size>50</max-pool-size>
            <allow-multiple-users>true</allow-multiple-users>
        </xa-pool>
```

## How to tune JVM memory settings 
The tool runs by default with 2GB memory but if you like to test with higher or lower values
use the below settings of the fail safe plugin inside pom.xml
```xml
<memoryOptions>2048</memoryOptions>
```

### Running the performance test
Run the performance test (uncomment the @Ignore above the performance test method        
Please  make sure that correct values are set for the following attributes to get expected test results

```xml
  <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-failsafe-plugin</artifactId>
        <configuration>
          <systemPropertyVariables>
             <generateTestData>true</generateTestData>
             <eventsStreamCount>10</eventsStreamCount>
             <eventsPerStreamCount>10</eventsPerStreamCount>
             <databaseEventStreamCount>10</databaseEventStreamCount>
             <databaseEventLogCount>100</databaseEventLogCount>
             <runTest>true</runTest>
             <streamsProcessedCountStepInfo>2</streamsProcessedCountStepInfo>
             <testDataCountStepInfo>10</testDataCountStepInfo>
             <debug>false</debug>
             <memoryOptions>3098Mb</memoryOptions>
          </systemPropertyVariables>
        </configuration>
    </plugin>
 ```

| Setting               | Description   |Example Values  |
| ----------------------|:-------------:| -----:|
| generateTestData      | Will drop and create new tables using liquibase and generate test data| true or false|
| eventsStreamCount     | Used to specify the number of event streams to be created as test data|  100 |
| eventsPerStreamCount | Used to specify the number of event log entries to be created as test data|  100 |
| databaseEventStreamCount| Used to specify the number of event Stream entries present before starting the test| 100|  
| databaseEventLogCount     | Used to specify the number of event log entries present before starting the test| 100|  
| runTest | Run the test or not| true or false|
| streamsProcessedCountStepInfo | How often we need to collect run stats A value of 10 means print log message after event 10 streams have been processed on each pass| 10 |
|testDataCountStepInfo      | How often we need to collect test data generation stats stats , A value of 10 means print log message after event 10 events have been processed | 10 |
|memoryOptions|by default with 2GB memory but if you like to test with higher or lower values|1024Mb|
#### GenerateDataOnly
Performance test can be run just to generate test data only for that please set the generateDataOnly to true on the pom.xml fail safe plugin configuraiton
```xml
*<generateDataOnly>true</generateDataOnly>*
```
#### GenerateTestData
In order to generate Test data before the acutal tuning test please set the generateDataOnly to true on the pom.xml fail safe plugin configuraiton
```xml
<generateTestData>true</generateTestData>*
```
#### Required eventsStreamCount and eventsPerStreamCount
In order to generate Test data before the actual tuning test please set the generateDataOnly to true on the pom.xml fail safe plugin configuration
```xml
    <eventsStreamCount>100</eventsStreamCount>
    <eventsPerStreamCount>10</eventsPerStreamCount>
```
Note:
We need to set this irrespective of whether we are generating test data or not as it would be required to check initial data set up before transformation begins


Run the test
```bash
    ~/cpp/stream-transformation-tool/stream-transformation-test/stream-transformation-performance-test$ mvn -f pom.xml clean integration-test -Dit.test=StreamTransformationPerformanceIT#shouldTransformEventInEventStore
```
### How to collect stats at end of the test

### How to run the test with custom transformations while running the test
By default the test uses the example transformation available to it during the run for doing performance testing
If you need to use your custom stream transformations then remove the generated stream-transformation-performance-test-5.2.0-SNAPSHOT.jar and replace with your custom transformation (file name like stream-transformations*.jar)

### How to debug the event transformation while running the test
If you need to debug the even transformation while running the test then we have to set debug to true inside pom.xml fail safe plugin systemPropertyVariables as below
```xml
             <debug>true</debug>
  ```
- Runt the test
- The test will start and wait for listener on port 5005
- Create a new Remote Java application to connect on debug port 5005
   <Insert Remote Java app configuration>
- Now you would be able to debug the application while the transformations happens

### Generate Test data using the main class GenerateTestData
This test data will be repeatedly used for multiple runs of the performance test
run the following maven command

```bash
 mvn exec:java -Dexec.mainClass="uk.gov.justice.framework.tools.transformation.GenerateTestData"  -Dexec.classpathScope="test"
```
*Note*:
If you have large test data you need to export and import as below before each test run
- Use data to export as CSV of the after generating test data 
- Use Postico to Import as CSV (match order) to import test data before each run of the performance test
