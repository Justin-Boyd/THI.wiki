# Task 1

Update the package manager to ensure that the remote repositories are in sync and install elasticsearch via APT.



# Task 2

Within /etc/elasticsearch/elasticsearch.yml, uncomment lines containing "http.pot" and "network.host", then set "network.host" to localhost. Save the file, then start the Elasticsearch service.



# Task 3

Install the kibana package via APT.



# Task 4

Within the /etc/kibana/kibana.yml file, uncomment lines containing "server.port", "server.host", and "elasticsearch.hosts". Then save the file and start the Kibana service.



# Task 5

Install the logstash package via APT.



# Task 6

In the /etc/logstash/logstash.yml file, uncomment lines containing "api.http.port", "api.http.host", and set "api.http.host" to 0.0.0.0.



# Task 7

Configure Logstash to enable communication with ElasticSearch by saving the folloing content under /etc/logstash/conf.d/logstash-sample.conf.
```
input { 
  beats {
    port => 9601
  } 
}

output {
  elasticsearch { hosts => ["localhost:9200"] }
}
```



# Task 8

Start Logstash with the configuration file created in the previous task.



# Task 9

Open a new terminal and connect to the central-db machine via SSH as "db_admin". Use "3PSaagYW" as the password. From within the SSH session, use curl with the -L and -O flags to download Packetbeat from [https://artifacts.elastic.co/downloads/beats/packetbeat/packetbeat-7.14.0-amd64.deb](https://artifacts.elastic.co/downloads/beats/packetbeat/packetbeat-7.14.0-amd64.deb). Once downloaded, use dpkg to install the Packetbeat package in the system.



# Task 10

From within the SSH session, comment out the line containing "output.elasticsearch" and its corresponding "hosts" parameter, and uncomment lines containing "output.logstash" and its corresponding "hosts" parameter with /etc/packetbeat/packetbeat.yml. Additionally, set the "hosts" parameter under "output.logstash" to [soc-station-01:9601].



# Task 11

From within the SSH session, start the Packetbeat service.



# Task 12

Open the web browser and browse to localhost on port 5601 to display Kibana's web view.



# Task 13

Create an index pattern named logstash* from the menu in the left pane, select Discover to visualize the flow.final field and display the data as a bar chart.

