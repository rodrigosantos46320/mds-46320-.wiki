```pequeno```
normal
# _**Getting started with the Elastic Stack**_

Looking for an Elastic Stack ("ELK" tutorial) that shows how to set up the Elastic Stack? In this tutorial, you learn how to get up and running quickly. First you install the core open source products:

* [ElasticSearch](https://www.elastic.co/docs#install-elasticsearch)

* [Kibana](https://www.elastic.co/docs#install-kibana)

* [Beats](https://www.elastic.co/docs#install-beats)

* [Logtash](https://www.elastic.co/docs#install-beats)

Then you learn how to implement a system monitoring solution that uses Metricbeat to collect server metrics and ship the data to Elasticsearch, where you can search and visualize the data by using Kibana. After you get the basic setup working, you add Logstash for additional parsing.  
                
To get started, you can install the Elastic Stack on a single VM or even on your laptop.
       
Implementing security is a critical step in setting up the Elastic Stack. To get up and running quickly with a sample installation, you skip those steps right now. Before sending sensitive data across the network, make sure you [secure the Elastic Stack](https://www.elastic.co/guide/en/elastic-stack-overview/6.6/elasticsearch-security.html) and enable [encrypted communications](https://www.elastic.co/guide/en/elastic-stack-overview/6.6/encrypting-communications.html).


## _**Before you begin**_

* See the [Elastic Support Matrix](https://www.elastic.co/support/matrix) for information about supported operating systems and product compatibility.

* Verify that your system meets the [minimum JVM requirements](https://www.elastic.co/support/matrix#matrix_jvm) for Logstash and Elasticsearch.


## _**Install Elasticsearch**_

[Elasticsearch](https://www.elastic.co/products/elasticsearch) is a real-time, distributed storage, search, and analytics engine. It can be used for many purposes, but one context where it excels is indexing streams of semi-structured data, such as logs or decoded network packets.

Elasticsearch can be run on your own hardware or using our hosted Elasticsearch Service on [Elastic Cloud](https://www.elastic.co/cloud), which is available on AWS and GCP. You can [try out the Elasticsearch Service](https://www.elastic.co/cloud/elasticsearch-service/signup) for free.

To download and install Elasticsearch, open a terminal window and use the commands that work with your system ([deb](https://www.elastic.co/guide/en/elastic-stack-get-started/current/get-started-elastic-stack.html#deb) for Debian/Ubuntu, [rpm](https://www.elastic.co/guide/en/elastic-stack-get-started/current/get-started-elastic-stack.html#rpm) for Redhat/Centos/Fedora, [mac](https://www.elastic.co/guide/en/elastic-stack-get-started/current/get-started-elastic-stack.html#mac) for OS X, and [win](https://www.elastic.co/guide/en/elastic-stack-get-started/current/get-started-elastic-stack.html#win) for Windows):



### deb:

curl -L -O https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-6.6.0.deb
sudo dpkg -i elasticsearch-6.6.0.deb
sudo /etc/init.d/elasticsearch start

### rpm:

curl -L -O https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-6.6.0.rpm
sudo rpm -i elasticsearch-6.6.0.rpm
sudo service elasticsearch start

### mac:

curl -L -O https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-6.6.0.tar.gz
tar -xzvf elasticsearch-6.6.0.tar.gz
cd elasticsearch-6.6.0
./bin/elasticsearch

### win:

1. Download the Elasticsearch 6.6.0 Windows zip file from the [Elasticsearch download](https://www.elastic.co/downloads/elasticsearch) page.
2. Extract the contents of the zip file to a directory on your computer, for example, C:\Program Files.
3. Open a command prompt as an Administrator and navigate to the directory that contains the extracted files, for example:

   cd C:\Program Files\elasticsearch-6.6.0
4. Start Elasticsearch:

For other operating systems, go to the [Elasticsearch download](https://www.elastic.co/downloads/elasticsearch) page.

To learn more about installing, configuring, and running Elasticsearch, read the[Elasticsearch Reference](https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html).


## _**Make sure Elasticsearch is up and running**_

To test that the Elasticsearch daemon is up and running, try sending an HTTP GET request on port 9200.

curl http://127.0.0.1:9200/

On Windows, if you don’t have cURL installed, point your browser to the URL.

You should see a response similar to this:

{
  "name" : "QtI5dUu",

  "cluster_name" : "elasticsearch",

  "cluster_uuid" : "DMXhqzzjTGqEtDlkaMOzlA",

  "version" : {

    "number" : "6.6.0",

    "build_flavor" : "default",

    "build_type" : "tar",

    "build_hash" : "00d8bc1",

    "build_date" : "2018-06-06T16:48:02.249996Z",

    "build_snapshot" : false,

    "lucene_version" : "7.3.1",

    "minimum_wire_compatibility_version" : "5.6.0",

    "minimum_index_compatibility_version" : "5.0.0"

   },

  "tagline" : "You Know, for Search"

}


## _**Install Kibana**_

[Kibana](https://www.elastic.co/products/kibana) is an open source analytics and visualization platform designed to work with Elasticsearch. You use Kibana to search, view, and interact with data stored in Elasticsearch indices. You can easily perform advanced data analysis and visualize your data in a variety of charts, tables, and maps.

If you are running our hosted Elasticsearch Service on [Elastic Cloud](https://www.elastic.co/cloud), then [Kibana can be enabled](https://www.elastic.co/guide/en/cloud/current/ec-enable-kibana.html) with the flick of a switch.

We recommend that you install Kibana on the same server as Elasticsearch, but it is not required. If you install the products on different servers, you’ll need to change the URL (IP:PORT) of the Elasticsearch server in the Kibana configuration file, kibana.yml, before starting Kibana.

To download and install Kibana, open a terminal window and use the commands that work with your system:

### **deb or rpm:**

curl -L -O https://artifacts.elastic.co/downloads/kibana/kibana-6.6.0-linux-x86_64.tar.gz
tar xzvf kibana-6.6.0-linux-x86_64.tar.gz
cd kibana-6.6.0-linux-x86_64/
./bin/kibana

### **mac:**

curl -L -O https://artifacts.elastic.co/downloads/kibana/kibana-6.6.0-darwin-x86_64.tar.gz
tar xzvf kibana-6.6.0-darwin-x86_64.tar.gz
cd kibana-6.6.0-darwin-x86_64/
./bin/kibana

### **win:**

1. Download the Kibana 6.6.0 Windows zip file from the [Kibana download](https://www.elastic.co/downloads/kibana)page.

2. Extract the contents of the zip file to a directory on your computer, for example, C:\Program Files.

3. Open a command prompt as an Administrator and navigate to the directory that contains the extracted files, for example:

   cd C:\Program Files\kibana-6.6.0-windows

4. Start Kibana:

For other operating systems, go to the [Kibana download](https://www.elastic.co/downloads/kibana) page.

To learn more about installing, configuring, and running Kibana, read the [Kibana Reference](https://www.elastic.co/guide/en/kibana/current/index.html).


## _**Launch the Kibana web interface**_

To launch the Kibana web interface, point your browser to port 5601. For example, http://127.0.0.1:5601/.


## _**Install Beats**_

The Beats are open source data shippers that you install as agents on your servers to send operational data to Elasticsearch. Beats can send data directly to Elasticsearch or via Logstash, where you can further process and enhance the data.

Each Beat is a separately installable product. In this tutorial, you learn how to install and run Metricbeat with the system module enabled to collect system metrics.

To learn more about installing and configuring other Beats, see the Getting Started documentation:

| **Elastib Beats**    | **To capture**     |
| ------------         | ------------       |
|[Auditbeat](https://www.elastic.co/guide/en/beats/auditbeat/6.6/auditbeat-getting-started.html)|Audit data           |
| [Filebeat](https://www.elastic.co/guide/en/beats/filebeat/6.6/filebeat-getting-started.html)|Log files      |
| [Functionbeat](https://www.elastic.co/guide/en/beats/functionbeat/6.6/functionbeat-getting-started.html)  | Cloud data     |
| [Heartbeat](https://www.elastic.co/guide/en/beats/heartbeat/6.6/heartbeat-getting-started.html)         | Availability monitoring      |
| [Journalbeat](https://www.elastic.co/guide/en/beats/journalbeat/6.6/journalbeat-getting-started.html)         | Systemd journals       |
|[Metricbeat](https://www.elastic.co/guide/en/beats/metricbeat/6.6/metricbeat-getting-started.html)         | Metrics       |
| [Packetbeat](https://www.elastic.co/guide/en/beats/packetbeat/6.6/packetbeat-getting-started.html)         |Network traffic      |
| [Winlogbeat](https://www.elastic.co/guide/en/beats/winlogbeat/6.6/winlogbeat-getting-started.html)       | Windows event logs     |


## _**Install Metricbeat**_

To download and install Metricbeat, open a terminal window and use the commands that work with your system:

### deb:

curl -L -O https://artifacts.elastic.co/downloads/beats/metricbeat/metricbeat-6.6.0-amd64.deb
sudo dpkg -i metricbeat-6.6.0-amd64.deb

### rpm:

curl -L -O https://artifacts.elastic.co/downloads/beats/metricbeat/metricbeat-6.6.0-x86_64.rpm
sudo rpm -vi metricbeat-6.6.0-x86_64.rpm

### mac:

curl -L -O https://artifacts.elastic.co/downloads/beats/metricbeat/metricbeat-6.6.0-darwin-x86_64.tar.gz
tar xzvf metricbeat-6.6.0-darwin-x86_64.tar.gz

### win:

1. Download the Metricbeat Windows zip file from the [Metricbeat download](https://www.elastic.co/downloads/beats/metricbeat)page.

2. Extract the contents of the zip file into C:\Program Files.

3. Rename the metricbeat-6.6.0-windows directory to Metricbeat.

4. Open a PowerShell prompt as an Administrator (right-click the PowerShell icon and select Run As Administrator).

5. From the PowerShell prompt, run the following commands to install Metricbeat as a Windows service:

   PS > cd 'C:\Program Files\Metricbeat'
   PS C:\Program Files\Metricbeat> .\install-service-metricbeat.ps1
   If script execution is disabled on your system, set the execution policy for the current session to allow          
   the script to run. For example: PowerShell.exe -ExecutionPolicy UnRestricted -File .\install-service-    
   metricbeat.ps1.

For other operating systems, go to the [Beats download](https://www.elastic.co/downloads/beats) page.


## Ship system metrics to Elasticsearch

Metricbeat provides pre-built modules that you can use to rapidly implement and deploy a system monitoring solution, complete with sample dashboards and data visualizations, in about 5 minutes.

In this section, you learn how to run the system module to collect metrics from the operating system and services running on your server. The system module collects system-level metrics, such as CPU usage, memory, file system, disk IO, and network IO statistics, as well as top-like statistics for every process running on your system.

**Before you begin**: Verify that Elasticsearch and Kibana are running and that Elasticsearch is ready to receive data from Metricbeat.

To set up the system module and start collecting system metrics:

1. From the Metricbeat install directory, enable the system module:

### deb and rpm:

   sudo metricbeat modules enable system

### mac:

   ./metricbeat modules enable system

### win:

   PS C:\Program Files\Metricbeat> .\metricbeat.exe modules enable system

2. Set up the initial environment:

### deb and rpm:

### mac:

### win:

   PS C:\Program Files\Metricbeat> metricbeat.exe setup -e

   The setup command loads the Kibana dashboards. If the dashboards are already set up, omit this command. 
   The -e flag is optional and sends output to standard error instead of syslog.

3. Start Metricbeat:

### deb and rpm:

   sudo service metricbeat start

### mac:

### win:

   PS C:\Program Files\Metricbeat> Start-Service metricbeat

Metricbeat runs and starts sending system metrics to Elasticsearch.


## Visualize system metrics in Kibana

To visualize system metrics, open your browser and navigate to the Metricbeat system overview dashboard: http://localhost:5601/app/kibana#/dashboard/Metricbeat-system-overview

If you don’t see data in Kibana, try changing the date range to a larger range. By default, Kibana shows the last 15 minutes. If you see errors, make sure Metricbeat is running, then refresh the page.

Metricbeat system overview                                         
Click Host Overview to see detailed metrics about the selected host.


Metricbeat host overview                                            
Now that you know how to set up the simplest architecture for the Elastic Stack—one or more Beats sending event data directly to an Elasticsearch instance running on the same server—let’s add Logstash.

## Install Logstash

[Logstash](https://www.elastic.co/products/logstash) is a powerful tool that integrates with a wide variety of deployments. It offers a large selection of plugins to help you parse, enrich, transform, and buffer data from a variety of sources.

To download and install Logstash, open a terminal window and use the commands that work with your system:

### deb:

curl -L -O https://artifacts.elastic.co/downloads/logstash/logstash-6.6.0.deb
sudo dpkg -i logstash-6.6.0.deb

### rpm:

curl -L -O https://artifacts.elastic.co/downloads/logstash/logstash-6.6.0.rpm
sudo rpm -i logstash-6.6.0.rpm

### mac:

curl -L -O https://artifacts.elastic.co/downloads/logstash/logstash-6.6.0.tar.gz
tar -xzvf logstash-6.6.0.tar.gz

### win:

Download the Logstash 6.6.0 Windows zip file from the [Logstash download](https://www.elastic.co/downloads/logstash) page.             
Extract the contents of the zip file to a directory on your computer, for example, C:\Program Files. Use a short path (fewer than 30 characters) to avoid running into file path length limitations on Windows.

For other operating systems, go to the [Logstash download](https://www.elastic.co/downloads/logstash) page.

To learn more about installing, configuring, and running Logstash, read the[Logstash Reference](http://www.elastic.co/guide/en/logstash/6.6/index.html).

## Configure Logstash to listen for Beats input

Logstash provides [input plugins](http://www.elastic.co/guide/en/logstash/6.6/input-plugins.html) for reading from a variety of inputs. In this tutorial, you create a Logstash pipeline configuration that listens for Beats input and sends the received events to the Elasticsearch output.

To configure Logstash:

1. Create a new Logstash pipeline configuration file called 
``` demo-metrics-pipeline.conf.``` 
If you installed Logstash as a deb or rpm package, create the file in the Logstash config directory. The file must contain:

   * An input stage that configures Logstash to listen on port 5044 for incoming Beats connections.
   * An output stage that indexes events into Elasticsearch. The output stage also configures Logstash to write to the Metricbeat index.

For example:

```
input {
  beats {
    port => 5044
  }
}

# The filter part of this file is commented out to indicate that it
# is optional.
# filter {
#
# }

output {
  elasticsearch {
    hosts => "localhost:9200"
    manage_template => false
    index => "%{[@metadata][beat]}-%{[@metadata][version]}-%{+YYYY.MM.dd}"
  }
}
```


   When you start Logstash with this pipeline configuration, Beats events are routed 
   through Logstash, where you have full access to Logstash capabilities for collecting, 
   enriching, and transforming data.

## Start Logstash

   Use the command that works with your system. If you installed Logstash as a deb or rpm package, make sure the config file is in the ```config``` directory.

### deb:

sudo /etc/init.d/logstash start

### rpm:

sudo service logstash start

###mac:

./bin/logstash -f demo-metrics-pipeline.conf

### win:

bin\logstash.bat -f demo-metrics-pipeline.conf
If you receive JVM error messages, check your Java version as shown in [Installing Logstash](http://www.elastic.co/guide/en/logstash/6.6/installing-logstash.html).

Logstash starts listening for events from the Beats input. Next you need to configure Metricbeat to send events to Logstash.

## Configure Metricbeat to send events to Logstasth

Metricbeat sends events to Elasticsearch by default. To send events to Logstash, modify the Metricbeat configuration file, metricbeat.yml. You’ll find this file under the Metricbeat install directory, or /etc/metricbeat for rpm and deb.

Disable the output.elasticsearch section by commenting it out, then enable the output.logstash section by uncommenting it:

#-------------------------- Elasticsearch output ------------------------------

#output.elasticsearch:

  #Array of hosts to connect to.

  #hosts: ["localhost:9200"]
.
.
.

#----------------------------- Logstash output --------------------------------

output.logstash:

  #The Logstash hosts

  hosts: ["localhost:5044"]


Save the file, then restart Metricbeat to apply the configuration changes.

Logstash reads from the Beats input and indexes events into Elasticsearch. You haven’t defined a filter section yet, so Logstash simply forwards events to Elasticsearch without additional processing. Next, you learn how to define the filter stage.

## Define a filter to extract data from a field

The system metrics collected by Metricbeat include a field called cmdline that contains the full command-line arguments used to start system processes. For example:

    "cmdline": "/Applications/Firefox.app/Contents/MacOS/plugin        
     container.app/Contents/MacOS/plugin-container -childID 3             
    -isForBrowser -boolPrefs 36:1|299:0| -stringPrefs 285:38;{b77ae304-9f53-a248-8bd4-                       
    a243dbf2cab1}| -schedulerPrefs                                              
    0001,2 -greomni /Applications/Firefox.app/Contents/Resources/omni.ja -appomni                   
    /Applications/Firefox.app/Contents/Resources/browser/omni.ja -appdir                            
    /Applications/Firefox.app/Contents/Resources/browser -profile                         
    /Users/dedemorton/Library/Application Support/Firefox/Profiles/mftvzeod.default-                        
    1468353066634                                                  
    99468 gecko-crash-server-pipe.99468 org.mozilla.machname.1911848630 tab"

Rather than sending the whole command-line argument to Elasticsearch, you might want to send just the command’s path. One way to do that is by using a Grok filter. Learning Grok is beyond the scope of this tutorial, but if you want to learn more, see the [Grok filter plugin](http://www.elastic.co/guide/en/logstash/6.6/plugins-filters-grok.html) documentation.

To extract the path, add the following Grok filter between the input and output sections in the Logstash config file that you created earlier:

Uses a pattern to match the path, then stores the path in a field calledcmdline_path.

Removes the original field, cmdline, so it’s not indexed in Elasticsearch.

