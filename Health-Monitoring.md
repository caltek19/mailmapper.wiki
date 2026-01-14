**mailMAPPER** monitors its own health. By default, it is configured to send out alerts via Mattermost/SMTP when the inbox is unreachable. 

mailMAPPER also creates a “heartbeat” that updates with every step of the processing pipeline, plus it creates a .lock file when the pipeline starts and a .p1 sidecar when uploading to Paperless-ngx. If the heartbeat is stale (does not reach END status and does not update for a specified interval) and no .lock or .p1 exists, an alert will be sent. 

**Email Tracing**
At regular intervals (every 30 minutes by default), mailMAPPER sends a tracer email to its own inbox using a remote SMTP. The pipeline will process the tracer, log the activity, and  then suppress (will not upload to Paperless-ngx). mailMAPPER regularly checks the logs. The consistent processing of a tracer at specified intervals means that the inbox can receive emails and mailMAPPER can send notifications. An alert will be sent if no tracer email is processed/logged after a specified interval.

**Remote Monitor**
The above health monitoring functions run in mailMAPPER’s own server, and will continue to work only for as long as the server itself is running. mailMAPPER’s Remote Monitor runs on a separate server in a remote location. If messages in the inbox remain unread for more than 30 minutes, the Remote Monitor will send out an alert. To avoid duplicate alerts and false positives, the Remote Monitor can be optionally configured to send out an alert only if the main mailMAPPER server’s IP is actually reachable (meaning the pipeline is stalled for reasons other than connectivity issues). This option is preferable if mailMAPPER is not configured to run 24/7.
