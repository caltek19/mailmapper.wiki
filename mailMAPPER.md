
<img width="630" height="122" alt="mailmapper_logo" src="https://github.com/user-attachments/assets/cc21fec2-a8f9-4d41-acb0-2724efd1216a" />





mailMAPPER is an extract, transform, upload solution built on python using open source apps and libraries. mailMAPPER works completely in the background and uses Paperless-ngx as a front-end for document management, Vikunja for task management, and Mattermost for alerts and reports.

This project provides an efficient oversight for inbox monitoring and email delivery. **mailMAPPER** may be of special interest to Philippine lawyers as it also provides — 

- proof of compliance that they “regularly and diligently monitor the inboxes of their e-mail addresses of record”,
- proof of compliance that they “ensur[e] that they will be able to receive a transmittal e-mail”, and 
- a proof of receipt of emails sent to the courts and opposing parties


Current release is mailMAPPER ver. 0.98.8.6b

Features/Fixes

- Add an invisible sentinel value to ETL Notes to avoid duplicate upload to Paperless-ngx
- Poll and alert for stale pipeline hearbeat
- Prefilter gmail inbox to prevent extraction of unimportant documents
- Flag invalid or malformed PDFs
- Fix: rename and upload true but mislabeled PDFs
- Fix: download and extract PDFs in links 
- Fix: corrected logic on when to merge PDFs or upload them as separate Paperless docs
- Scrape and whitelist opposing party email address from inbound emails from courts
- Prune list of opposing party email addresses upon case termination
- Alert Docket for documents not timely uploaded to Feng Office
- Add "updated" tag to Paperless docs when uploaded to Feng Office
- Update Paperless documents by adding Feng Office's WORKSPACE and TEAM fields
- Create Table of Contents for merged PDFs
- Remove docket members from the TEAM field
- Add repeating email tracer with email alerts and logs to ensure and prove if required that extraction pipeline is working 
- Post alerts to a local Mattermost server when internet connection is down
- Offsite monitoring of inbox and alerts for stale emails
- Fix: change scoring logic for more reliable determination of Main File (now uses 'matches minus mismatches')
- Create task list based on WIPO database
- Periodically create/update tasks for trademark/service mark maintenance in Vikunja
