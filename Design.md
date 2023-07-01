# High Level Design

```mermaid
---
title: High Level Design Diagram - 1 Way Sensor
---
  graph TD;
      subgraph Slack
        id10(Webhook) --> id11(Channel)
      end
      subgraph Home Automation Pi 
        id1((Sensor)) -- sends status periodically -->id2(MQTT);
        id2-.Event Trigger Listener.->id3(Custom Script);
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
          id9 --> id10
          id9--update status--> id5
          id9 --update status --> id6 
        end 
        subgraph Backend
          backend1(API - historical)-.read.-> id5
          backend2(API - current) -.read.-> id6
        end
      end
      subgraph Webpage
        frontend1(historical graph) <--rest api request and response--> backend1
        frontend2(current graph) <--rest api request and response--> backend2
      end
``` 
```mermaid
---
title: High Level Design Diagram - 2 Way Sensor
---
  graph TD;
      subgraph Slack
          id11(Slack Webhook) --> id12(Monitor Channel)
      end
      subgraph Home Automation Pi 
        id1((Sensor)) -- publish -->id2(MQTT 1);
        id2-.Event Trigger Listener.->id3(Custom Script);
        pi1(Home Automation Webhook) --event trigger --> mqtt2(MQTT 2)
        mqtt2 --request for action--> id1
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
        frontend3(Action button) --> pi1
      end
``` 
# Class Diagram

# Big Query
```mermaid
---
title: Big Query Class Diagram
---
classDiagram
  class Sensor {
    +String id
    +boolean active
    +timestamp createTs
    +timestamp updateTs
    +getId()
    +setId(String)
    +getActive()
    +setActive(boolean)
    +getCreateTs()
    +setCreateTs(timestamp)
    +getUpdateTs()
    +setUpdateTs(timestamp)
  }


  class TwoWaySensor {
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