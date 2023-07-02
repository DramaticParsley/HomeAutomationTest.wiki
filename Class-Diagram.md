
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