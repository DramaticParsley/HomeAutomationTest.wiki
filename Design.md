# High Level Design

```mermaid
---
title: High Level Design Diagram - 2 Way Sensor
---
  flowchart TD
    subgraph Slack
      slackWebhook(Slack Webhook)
      slackChannel(Monitor Channel)
    end
    subgraph NAS
      nas(NAS)
    end
    subgraph Sensor
      sensorType{Type of Sensor}
      otherSensor(Other Sensor)
      sensor((Sensor))
    end
    subgraph Home Automation Pi 
      haIntegration(Home Assistant Integration)
      script1(Critical or Warning sensor status script)
      %% Database
      sqlMaria[(MariaDb Short Term Storage)]
      sqlInflux[(Influx DB Medium Term Storage)]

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
    end
    subgraph GCP Bok Bok
      cloudRun1(Backend REST API)
    end 
    
    
    nas -.Mounted.-> sqlInflux

    %% communication between sensor + pi + mqtt
    sensor      --> sensorType
    sensorType  --> otherSensor
    otherSensor --> haIntegration
    haIntegration --> timeSchedulerMqtt
    timeSchedulerMqtt --> mqttHeartbeat
    haIntegration --> stateChangeTrigger
    stateChangeTrigger --> mqttStatus
      
    %% Data Storage from MQTT
    mqttStatus    --> sqlMaria
    mqttRequest   --> sqlMaria
    mqttResponse  --> sqlMaria
    mqttHeartbeat --> sqlMaria
    sqlMaria      --> timeSchedulerSql
    timeSchedulerSql--> sqlInflux

    %% Slack notification flow
    slackWebhook --> slackChannel

    %% Storage flows
    sqlMaria   -.Fetches Data.-> cloudRun1
    sqlInflux  -.Fetches Data.-> cloudRun1
    cloudRun1 --Request to Sensor --> haWebhook
    haWebhook --Request to Sensor --> mqttRequest
    mqttResponse --> cloudRun1
``` 