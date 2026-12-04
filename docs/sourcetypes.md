---
layout: default
title: Sourcetypes
nav_order: 6
---
# Sourcetypes

Assign `qnap:syslog` on the syslog or file monitor input. This add-on does not rename sourcetypes.

| Sourcetype   | Description                  |
| ------------ | ---------------------------- |
| qnap:syslog  | QNAP QES logs via syslog     |

## Fields

`qnap:syslog` extracts `dvc_name`, `log_source`, `log_level`, `user`, `src_ip`, `message`, `log_type`, `session_id`, `cid`, `hw_component`, `hw_component_status`, `protocol`, and `vendor_action`.

The add-on sets `app` to QES, `vendor` to QNAP, and `product` to QES. It calculates `src` from `src_ip`, `dvc` from `dvc_name`, and lowercases `dvc_name`. It also calculates `dest` from `dest`, `dest_name`, `dest_ip`, or `dest_host` when one of those fields is present.

## CIM mappings

| Event type | Tag | Search |
| --- | --- | --- |
| user_login | authentication | sourcetype="qnap*" "Action: Login" |
| user_login_sucessful | authentication | sourcetype="qnap*" "Action: Login OK" |
| user_login_failed | authentication | sourcetype="qnap*" "Action: Login Fail" |
| system_log | change | sourcetype="qnap*" logtype="System log" |
| firmware_upgrade | change | sourcetype="qnap*" logtype="Firmware Upgrade" |
| qnap_default_user | default | sourcetype="qnap*" user="admin" |

The `system_log` and `firmware_upgrade` searches use the field name `logtype`, as written in the event types. The `qnap:syslog` extraction writes `log_type`.

The `qnap_actions` lookup maps `vendor_action` to the CIM `action` field.

| vendor_action | action |
| --- | --- |
| Login OK | success |
| Login Fail | failure |
