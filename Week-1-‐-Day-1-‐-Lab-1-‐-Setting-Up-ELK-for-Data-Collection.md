# Task 1

Update the package manager to ensure that the remote repositories are in sync and install elasticsearch via APT.

![Task 1](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Setting%20Up%20ELK%20for%20Data%20Collection/Task%201.png)

# Task 2

Within /etc/elasticsearch/elasticsearch.yml, uncomment lines containing "http.pot" and "network.host", then set "network.host" to localhost. Save the file, then start the Elasticsearch service.

![Task 2](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Setting%20Up%20ELK%20for%20Data%20Collection/Task%202.png)

# Task 3

Install the kibana package via APT.

![Task 3](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Setting%20Up%20ELK%20for%20Data%20Collection/Task%203.png)

# Task 4

Within the /etc/kibana/kibana.yml file, uncomment lines containing "server.port", "server.host", and "elasticsearch.hosts". Then save the file and start the Kibana service.

![Task 4](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Setting%20Up%20ELK%20for%20Data%20Collection/Task%204.png)

# Task 5

Install the logstash package via APT.

![Task 5](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Setting%20Up%20ELK%20for%20Data%20Collection/Task%205.png)

# Task 6

In the /etc/logstash/logstash.yml file, uncomment lines containing "api.http.port", "api.http.host", and set "api.http.host" to 0.0.0.0.

![Task 6](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Setting%20Up%20ELK%20for%20Data%20Collection/Task%206.png)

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

![Task 7](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Setting%20Up%20ELK%20for%20Data%20Collection/Task%207.png)

# Task 8

Start Logstash with the configuration file created in the previous task.

![Task 8](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Setting%20Up%20ELK%20for%20Data%20Collection/Task%208.png)

# Task 9

Open a new terminal and connect to the central-db machine via SSH as "db_admin". Use "3PSaagYW" as the password. From within the SSH session, use curl with the -L and -O flags to download Packetbeat from [https://artifacts.elastic.co/downloads/beats/packetbeat/packetbeat-7.14.0-amd64.deb](https://artifacts.elastic.co/downloads/beats/packetbeat/packetbeat-7.14.0-amd64.deb). Once downloaded, use dpkg to install the Packetbeat package in the system.

![Task 9](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Setting%20Up%20ELK%20for%20Data%20Collection/Task%209.png)

# Task 10

From within the SSH session, comment out the line containing "output.elasticsearch" and its corresponding "hosts" parameter, and uncomment lines containing "output.logstash" and its corresponding "hosts" parameter with /etc/packetbeat/packetbeat.yml. Additionally, set the "hosts" parameter under "output.logstash" to [soc-station-01:9601].

![Task 10](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Setting%20Up%20ELK%20for%20Data%20Collection/Task%2010.png)

# Task 11

From within the SSH session, start the Packetbeat service.

![Task 11](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Setting%20Up%20ELK%20for%20Data%20Collection/Task%2011.png)

# Task 12

Open the web browser and browse to localhost on port 5601 to display Kibana's web view.

![Task 12](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Setting%20Up%20ELK%20for%20Data%20Collection/Task%2012.png)

# Task 13

Create an index pattern named logstash* from the menu in the left pane, select Discover to visualize the flow.final field and display the data as a bar chart.

![Task 13](https://github.com/Justin-Boyd/THI/blob/main/Images/Labs/Setting%20Up%20ELK%20for%20Data%20Collection/Task%2013.png)