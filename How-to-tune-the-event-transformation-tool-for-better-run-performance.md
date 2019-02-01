# Tool performance tuning 

## Steps before running the tool for actual stream transformation 
It is highly recommended to find the optimal settings for the below paramer before running the actual run of the tool for stream  transformation

Tool running performance depends on the correct value of the following 3 parameters in the standalone-ds.xml
    - Thread pool min/max settings for the managed executor service
    - Connection pool min/max settings for the Event store data source
    - JVM memory settings
 
## How to run the tuning tests
1. Checkout the stream-transformation-tool Project from Github
2. Run mvn clean install 
3. Generate Test data 

### How to generate test Generate Test Data
Make sure there is a Database called frameworkeventstore is available with username as framework and password framework  as defined in standalone-ds.xml. The test uses JDBC to run the event data generation and transformation
Note: standalone-ds.xml is present in stream-transformation-tool/stream-transformation-test/stream-transformation-performance-test/src/resources

`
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
`

Generate Test data using the main class GenerateTestData
This test data will be repeatedly used for multiple runs of the performance test
run the following maven command
'''
 mvn exec:java -Dexec.mainClass="uk.gov.justice.framework.tools.transformation.GenerateTestData"  -Dexec.classpathScope="test"

'''

*Note*:
If you have large test data you need to export and import as below
Use dat to export as CSV of the after generating test data 
Use Postico to Import as CSV (match order) to import test data before each run of the performance test

5. Tune various required settings as per

## How to tune Thread pool min and max parameters 
    ```xml
          <managed-executor-service
             name="event-tool"
             jndi-name="java:jboss/ee/concurrency/executor/default"
             context-service="default"
             thread-factory="default"
             hung-task-threshold="60000"
             *core-threads="28"
             max-threads="35"*
             keepalive-time="5000"
             queue-length="1000000"
             reject-policy="RETRY_ABORT"/>
          </managed-executor-services>
    ```xml

## How to tune connection pool size min and max parameters 
    ```xml
        <xa-pool>
            *<min-pool-size>1</min-pool-size>
            <initial-pool-size>30</initial-pool-size>
            <max-pool-size>50</max-pool-size>*
            <allow-multiple-users>true</allow-multiple-users>
        </xa-pool>
    '''xml

## How to tune JVM memory settings 
    ```xml
  java -jar *-Xms1025m* -Dorg.wildfly.swarm.mainProcessFile=/Fully/Qualified/Path/processFile -Devent.transformation.jar=stream-    transformations-0.0.1-SNAPSHOT.jar event-tool-0.0.1-SNAPSHOT-swarm.jar -c standalone-ds.xml
    ```xml
    
### Running the performance test
Run the performance test (uncomment the @Ignore above the performance test method        

#### GenerateDataOnly
Performance test can be run just to generate test data only for that please set the generateDataOnly to true on the pom.xml fail safe plugin configuraiton
*<generateDataOnly>true</generateDataOnly>*

#### GenerateTestData
In order to generate Test data before the acutal tuning test please set the generateDataOnly to true on the pom.xml fail safe plugin configuraiton
*<generateTestData>true</generateTestData>*

#### Required eventsStreamCount and eventsPerStreamCount
In order to generate Test data before the acutal tuning test please set the generateDataOnly to true on the pom.xml fail safe plugin configuraiton
*
    <eventsStreamCount>100</eventsStreamCount>
    <eventsPerStreamCount>10</eventsPerStreamCount>
*
Note:
We need to set this irrespective of whether we are generating test data or not as it would be required to check inital data set up before transformation begins


'''xml
 <plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-failsafe-plugin</artifactId>
        <configuration>
            <systemPropertyVariables>
                <generateTestData>true</generateTestData>
                <eventsStreamCount>100</eventsStreamCount>
                <eventsPerStreamCount>10</eventsPerStreamCount>
                <generateDataOnly>true</generateDataOnly>
             </systemPropertyVariables>                
        </configuration>
  </plugin>
 '''xml
 
Run the test
`
    ~/cpp/stream-transformation-tool/stream-transformation-test/stream-transformation-performance-test$ mvn -f pom.xml clean integration-test -Dit.test=StreamTransformationPerformanceIT#shouldTransformEventInEventStore
`
### How to collect stats at end of the test
 
### How to debug the tool while running the test
  '''xml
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
                        <transformationJar></transformationJar>
                    </systemPropertyVariables>
 '''xml