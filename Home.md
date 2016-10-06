Welcome to divaStats


# About

# Sample screnshots
There are some screenshots of the visualizations and dashboards we are using [here](Screenshots). But the greatness of the system is **flexibility**; you can easily create/modify visualizations. Try it!!!

# Why?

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