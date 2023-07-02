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
    subgraph Sensor
      %% Descriptor
      sensorType{Type of Sensor}
      otherSensor(Other Sensor)
      sensor((Sensor))
    end
    subgraph Home Automation Pi 
      %% Node List
      %% Object
      haIntegration(Home Assistant Integration)
      subgraph MQTT Topics
        mqttStatus(MQTT Status Topic)
        mqttRequest(MQTT Sensor Request Topic)
        mqttResponse(MQTT Sensor Response Topic)
        mqttHeartbeat(MQTT Heartbeat Topic)
      end
      subgraph Automation Triggers MQTT
        timeSchedulerMqtt(Cron Trigger)
        haWebhook(Home Automation Webhook)
        stateChangeTrigger(Sensor State Change Trigger : Number range, event based, etc)
      end
      subgraph Automation Triggers Storage
        timeSchedulerSql(Cron Trigger)
      end
      script1(Critical or Warning sensor status script)


      %% Database
      sql[(MariaDb Short Term Storage)]
      sql2[(Influx DB Medium Term Storage)]

      %% communication between sensor + pi + mqtt
      sensor      --> sensorType
      sensorType  --> otherSensor
      otherSensor --> haIntegration
      haIntegration --> timeSchedulerMqtt
      timeSchedulerMqtt --> mqttHeartbeat
      haIntegration --> stateChangeTrigger
      stateChangeTrigger --> mqttStatus
      
      %% Data Storage from MQTT
      mqttStatus    --> sql
      mqttRequest   --> sql
      mqttResponse  --> sql
      mqttHeartbeat --> sql
      sql           --> timeSchedulerSql
      timeSchedulerSql--> sql2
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