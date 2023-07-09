# ICP Monitor

1) Power Meter Pulse Sensor
      1. Photo Diode Sense
      2. ESP 8266, running ESP Easy.
 
      1. `         • Generic - Pulse counter`
      1. `          • GPIO ← Pulse`
      1. `          • Delta`
      1. `          • Change`
      1. `         • Interval 60 Seconds.`

   ` <Insert Wiring Diagram>`
----
2. MySQL 
      1. Can be a docker container running on a Raspberry Pi
      2. ` <Insert container instructions/ compose file>`
----
3) Python Script
      1. Works by pulling the data from the JSON
      2. Then it puts the data into MySQL. 
      3. Needs to be triggered where that is by Cron or Node-Red etc. 
----
4) Grafana **
    1. `<can be a docker container on a Raspberry Pi>`
    2. `<Insert container instructions/ compose file>`
    3. Connect to MySQL DB. 
    4. Create a Graph. `

















