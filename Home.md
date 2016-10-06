Welcome to divaStats, an elk setup for analysing Oracle Diva Archive statistics


# About
We've been using Diva for a long time. Nice software. But we always missed the capacity to have statistics about how things are going, both for troubleshooting and diagnosing. Recently, in version 7, a dashboard has been added, with some useless graphs that just slows application start.

We solved the need with some custom made SQL*Plus queries to the database, but it's slow, difficult and just the last days of requests and events are in the database.

Then, the elk stack (Elastisearch, Logstash and Kibana) crossed our path. Awesome tool! We prepared some SQL*Plus for extracting requests & events from the database, some logstash config to load the data into elasticsearch and soon we were creating nice graphs using kibana.

We tidied the scripts and packaged everything to create a vm with all installed and configured.


This work has been done in our spare time, while working for Corporació Catalana de Mitjans Audiovisuals, the public broadcaster of Catalonia (http://www.ccma.cat)


# Sample screnshots
There are some screenshots of the visualizations and dashboards we are using [here](Screenshots). But the greatness of the system is **flexibility**; you can easily create/modify visualizations. Try it!!!


Notes:
* divaStats require Diva Archive 7. But adapting to Diva Archive 6 is not difficult. Just a matter of changing the SQL*Plus files that extracts information from Diva, because the column names changed between versions

# Installation
Easy peasy if you have VirtualBox+Vagrant+Ansible installed. Read the [installation page](installation) for more details

# Usage
Open browser and point to (http://localhost:8080/kibana4/). You'll see a page asking to select the **Time-Field name**
![Choose Time-Field name](https://github.com/tcomerma/divaStats/blob/master/images/screen-select_time_field.png) 
Choose **@timestamp** and hit **create**. Then, you are ready to go.

There is also Kopf (for administering indexes) installed: http://localhost:8080/_plugin/kopf/

# Sample data
There is some sample data (October 6th 2016) already loaded to play with.