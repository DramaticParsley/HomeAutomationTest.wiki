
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


  class TwoWaySens