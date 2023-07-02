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
      mqttStatus(MQTT Status Topic)
      mqttRequest(MQTT Sensor Request Topic)
      mqttResponse(MQTT Sensor Response Topic)
      mqttHeartbeat(MQTT Heartbeat Topic)
      timeScheduler1(Cron Trigger)
      script1(Critical or Warning sensor status script)
      haWebhook(Home Automation Webhook)

      %% Descriptor
      sensorType{Type of Sensor}
      mqttSensor( Sensor with MQTT)
      otherSensor(Other Sensor)

      %% Database
      sql[(MariaDb Short Term Storage)]

      %% communication between sensor + pi + mqtt
      sensor --> sensorType
      sensorType  --> mqttSensor
      sensorType  --> otherSensor
      mqttSensor  --> mqttStatus
      otherSensor --> mqttStatus
      mqttRequest --> mqttSensor
      mqttResponse<-- otherSensor
      
      %% Data Storage from MQTT
      mqttStatis   --> sql
      mqttRequest  --> sql
      mqttResponse --> sql
      mqttHeartBeat --> sql
      sql --> timeScheduler1
    end
``` 