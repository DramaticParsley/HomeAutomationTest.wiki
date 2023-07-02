# High Level Design

```mermaid
---
title: High Level Design Diagram - 2 Way Sensor
---
  flowchart TD
    subgraph Slack
      %% Node List
      slackWebhook(Slack Webhook)
      slackChannel(Monitor Channel)
      %% Action List
      slackWebhook --> slackChannel
    end
    subgraph Home Automation Pi 
      %% Node List
      %% Object
      sensor((Sensor))
      subgraph MQTT Topics
        mqttStatus(MQTT Status Topic)
        mqttRequest(MQTT Sensor Request Topic)
        mqttResponse(MQTT Sensor Response Topic)
        mqttHeartbeat(MQTT Heartbeat Topic)
      end
      timeScheduler1(Cron Trigger)
      script1(Critical or Warning sensor status script)
      haWebhook(Home Automation Webhook)

      %% Descriptor
      sensorType{Type of Sensor}
      otherSensor(Other Sensor)

      %% Database
      sql[(MariaDb Short Term Storage)]
      sql2[(Influx DB Medium Term Storage)]

      %% communication between sensor + pi + mqtt
      sensor      --> sensorType
      sensorType  --> otherSensor
      otherSensor --> mqttStatus
      
      %% Data Storage from MQTT
      mqttStatus    --> sql
      mqttRequest   --> sql
      mqttResponse  --> sql
      mqttHeartbeat --> sql
      sql           --> timeScheduler1
      timeScheduler1--> sql2
    end
    subgraph GCP Bok Bok
      %% Built Services
      cloudRun1(Backend REST API)

      %% Actions
      sql   -.Fetches Data.-> cloudRun1
      sql2  -.Fetches Data.-> cloudRun1
      cloudRun1 --> mqttRequest
      mqttResponse --> cloudRun1
    end 
``` 