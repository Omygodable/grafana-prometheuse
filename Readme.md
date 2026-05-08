## PromQL запросы для Dashboard

1. **Утилизация CPU (%)**

100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
text


2. **Load Average (1/5/15 мин)**
- 1 минута: `node_load1`
- 5 минут: `node_load5`
- 15 минут: `node_load15`

3. **Свободная оперативная память**

node_memory_MemFree_bytes
text


4. **Свободное место на диске (/)**

node_filesystem_avail_bytes{mountpoint="/", fstype!="rootfs"}

5. **Добален Alert на метрику CPU Usage**

6. **Сделаны скриншоты основных этапов**