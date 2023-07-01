# Webhook

[Documentation](https://www.home-assistant.io/docs/automation/trigger/#webhook-trigger)

## High Level Design - 1 Way Sensor

```mermaid
  graph TD;
      subgraph Home Automation Pi 
        id1((Temp Sensor)) -- sends status periodically -->id2(MQTT);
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
          id8 -.read table.-> id5
          id8 -.read table.-> id6
          id8 --upon failure trigger--> id9(Notification : Slack) 
        end 
      end
``` 



## High Level Design - 2 Way Sensor


```mermaid
  graph TD;
      subgraph Home Automation Pi 
        id1((Temp Sensor)) -- sends status periodically -->id2(MQTT);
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
          id8 -.read table.-> id5
          id8 -.read table.-> id6
          id8 --upon failure trigger--> id9(Notification : Slack) 
        end 
      end
``` 