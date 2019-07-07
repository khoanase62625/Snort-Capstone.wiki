# 1. Config Email
**Watcher**: Version:7.1
## 1. Config smtp
Remote to elasticsearch container
```
sudo docker exec -it --user root elasticsearch /bin/bash
```
- **-i**: interact with container
- **-t**: Allocate a pseudo-TTY
- **--user**: remote container with root account
- **/bin/bash**: call Bash shell
Edit `elasticsearch.yml`
```
vi ./config/elasticsearch.yml
```
Add this lines:
```
xpack.notification.email.account:
    gmail_account:
        profile: gmail
        smtp:
            auth: true
            starttls.enable: true
            host: smtp.gmail.com
            port: 587
            user: change_to_username@gmail.com
```
Add password to keystore
```
./bin/elasticsearch-keystore add xpack.notification.email.account.gmail_account.smtp.secure_password
```
Exit Elasticsearch container
```
exit
```
## 2. Config Watcher 
Open Kibana Management

Open Watcher

Create advanced watch

**ID**:snort-alert (customize with your choice)
**Name**:snort-alert (customize with your choice)
**Watch JSON**
```
{
  "trigger": {
    "schedule": {
      "interval": "5m"
    }
  },
  "input": {
    "search": {
      "request": {
        "search_type": "query_then_fetch",
        "indices": [
          "logstash-snort3j"
        ],
        "rest_total_hits_as_int": true,
        "body": {
          "size": 0,
          "query": {
            "bool": {
              "filter": {
                "range": {
                  "@timestamp": {
                    "gte": "{{ctx.trigger.scheduled_time}}||-30m",
                    "lte": "{{ctx.trigger.scheduled_time}}",
                    "format": "strict_date_optional_time||epoch_millis"
                  }
                }
              }
            }
          },
          "aggs": {
            "bucketAgg": {
              "terms": {
                "field": "json.rule.keyword",
                "size": 5
              },
              "aggs": {
                "group_by_msg": {
                  "terms": {
                    "field": "json.msg.keyword",
                    "size": 5
                  },
                  "aggs": {
                    "group_by_proto": {
                      "terms": {
                        "field": "json.proto.keyword",
                        "size": 5
                      },
                      "aggs": {
                        "group_by_dst_addr": {
                          "terms": {
                            "field": "json.dst_addr.keyword",
                            "size": 5
                          }
                        }
                      }
                    }
                  }
                }
              }
            }
          }
        }
      }
    }
  },
  "condition": {
    "script": {
      "source": "ArrayList arr = ctx.payload.aggregations.bucketAgg.buckets; for (int i = 0; i < arr.length; i++) { if (arr[i].doc_count > params.threshold) { return true; } } return false;",
      "lang": "painless",
      "params": {
        "threshold": 20
      }
    }
  },
  "actions": {
    "send-email": {
      "throttle_period_in_millis": 900000,
      "email": {
        "profile": "standard",
        "to": [
          "<admin_email@gmail.com>"
        ],
        "subject": "Snort Alert",
        "body": {
          "text": "{{#ctx.payload.aggregations.bucketAgg.buckets}}Rule: {{key}}, MSG: {{#group_by_msg.buckets}}{{key}}, PROTO: {{#group_by_proto.buckets}}{{key}}, DST_ADDR: {{#group_by_dst_addr.buckets}}{{key}}{{/group_by_dst_addr.buckets}}{{/group_by_proto.buckets}}{{/group_by_msg.buckets}}<br />{{/ctx.payload.aggregations.bucketAgg.buckets}}"
        }
      }
    },
    "send-sms": {
        "throttle_period": "15m",
        "webhook": {
            "method": "POST",
            "host": "localhost",
            "port": 8080,
            "path": "/sendsms",
            "body": "{{#ctx.payload.aggregations.bucketAgg.buckets}}Rule: {{key}}, MSG: {{#group_by_msg.buckets}}{{key}}, PROTO: {{#group_by_proto.buckets}}{{key}}, DST_ADDR: {{#group_by_dst_addr.buckets}}{{key}}{{/group_by_dst_addr.buckets}}{{/group_by_proto.buckets}}{{/group_by_msg.buckets}}<br />{{/ctx.payload.aggregations.bucketAgg.buckets}}"
        }
    }
  }
}
```
- **trigger**: How long will watcher check condition
- **input**: Query data from elasticsearch
- **condition**: check if data meet some condition to fire action
- **action**: action to take when condition is met

# 2. Config sms
**Webhook Service**: [Webhookd](https://github.com/ncarlier/webhookd)
**SMS Service**: [ShellMS](https://github.com/try2codesecure/ShellMS)
**Android device**
## 1. Create send sms script
```
mkdir ~/scripts
vim ~/scripts/sendsms
```
Paste this lines:
```
#!/bin/bash
### Format: Timestamp Rule Msg Proto Dst_addr Hits
### Check Watcher status after 5 minutes
sleep 5m
STATUS=$(curl -s -X GET "localhost:9200/_watcher/watch/send-email-sms" | jq --raw-output '.status.actions.send-email.last_execution.successful')
if [$STATUS != "true"]
then
PHONENUMBER="<Admin_phone_number>"
SMS=$1
#Send sms
adb shell am startservice --user 0 -n com.android.shellms/.sendSMS -e contact "$PHONENUMBER" -e msg $SMS
fi
```
## 2. Install Webhookd
```
sudo curl -s https://raw.githubusercontent.com/ncarlier/webhookd/master/install.sh | bash
```
Run webhookd
```
nohup webhookd --scripts ~/scripts & echo "webhookd has been stopped"
```
## 3. Install adb shell 
```
sudo apt install android-tools-adb
```
Start adb server
```
sudo adb start-server
```

## 4. Install ShellMS
- Connect Android device to ELK server and enable USB debug
- Download and install [ShellMS](https://f-droid.org/en/packages/com.android.shellms/)
- Grant ShellMS permisson to use SMS service