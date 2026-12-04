---
layout: default
title: Configuration
nav_order: 5
---
# Configuration
## Splunk
- Configure a new index (e.g. storage) for the new logs

### Receiving syslogs on Splunk
{: .important }
> It's recommended to use a separate and dedicated syslog solution (e.g. rsyslog, syslog-ng, etc).
- Configure new TCP port (e.g. 514) pointing to the new index using the "qnap:syslog" sourcetype

### Monitoring log files
- Configure a new file monitor input pointing to the new index using the "qnap:syslog" sourcetype

## QES
- Configure syslog outputs
For more information please refer to the [QNAP documentation](https://docs.qnap.com/operating-system/qes/2.0.x/en-us/GUID-0507EFC6-692D-4EFD-8410-3542709AF286.html).
