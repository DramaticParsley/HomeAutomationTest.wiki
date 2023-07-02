# High Level Design

```mermaid
---
title: High Level Design Diagram - 2 Way Sensor
---
  graph TD;
    subgraph Slack
        slackWebhook(Slack Webhook) --> slackChannel(Monitor Channel)
    end
    subgraph Home Automation Pi 
	  subgraph 
		timeScheduler1 (Cron Sceduler) --> nosql[(Influx DB)]
	  end
      sensor((Sensor)) -->sensorType{Type of Sensor}
	  sensorType --> mqttSensor( Sensor with MQTT)
	  sensorType --> otherSensor(Other Sensor)
	  mqttSensor --> mqtt1(MQTT Status Topic)
	  otherSensor --> mqtt1
	  mqtt2(MQTT Sensor Request) <-->mqttSensor
	  mqtt2 <--> otherSensor
	  mqtt2 --> sql[(MariaDb Short Term Storage)]
	  sql --> timeScheduler1
	  mqtt1 --> sql
      mqtt1 -.critical or warning.-> script1(Critical or Warning sensor status script)
      haWebhook(Home Automation Webhook) --> mqtt2(MQTT 2)
      mqtt2 <--request for action--> sensor
    end
    subgraph GCP Bok Bok
      subgraph main job
        id3--http call-->id4(GCP REST API : Serverless)
        id4--load--> id5(Long Term Storage : BQ)
        id4--load--> id6(Frequently Accessed Storage : Firebase)
      end 
      subgraph maintenance monitor
        id7(Periodic Scheduler) --> id8(Java Application)
        id5 -.read table.-> id8
        id6 -.read table.-> id8
        id8 --upon failure trigger--> id9(Failure)
        id9--update status--> id5
        id9 --update status --> id6 
        id9 --> id11
      end 
      subgraph Backend
        backend1(API - historical)-.read.-> id5
        backend2(API - current) -.read.-> id6
      end
    end
    subgraph Webpage
      frontend1(historical graph) <--rest api request and response--> backend1
      frontend2(current graph) <--rest api request and response--> backend2
      frontend3(Action button) --> haWebhook
    end
``` 
or {
    +String updateId
    +String updateContent
    +getUpdateId()
    +setUpdateId(String)
    +getUpdateContent()
    +setUpdateContent(String)
  }

  class TempHumiditySensor {
    +double temperature
    +double humidity
    +getTemperature(double)
    +getHumidity(double)
    +setTemperature(double)
    +setHumidity(double)
  }

  Sensor<|-- TwoWaySensor
  Sensor<|-- TempHumiditySensor 
```