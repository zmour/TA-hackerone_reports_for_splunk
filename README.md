HackerOne Vulnerability Reports Add-on for Splunk

**Download:** [hackerone-vulnerability-reports-add-on-for-splunk_100.tgz](https://github.com/zmour/TA-hackerone_reports_for_splunk/releases/latest)
Version 1.0.0 - Author: Ali Zemour (ali.zemour@gmail.com)

Collects the HackerOne vulnerability reports (program, state, severity, weakness, bounty, last activity) through the vendor REST API (https://github.com/elastic/integrations/tree/main/packages/hackerone). Events are written as JSON (`sourcetype=hackerone:report`); each input keeps a checkpoint so nothing is collected twice, retries 429 and 5xx errors with backoff, and sends every call through the add-on proxy. The API key is stored encrypted in Splunk and never written to events or logs.

INSTALLATION
Install on a heavy forwarder or on the search head (Splunk Cloud: IDM or Victoria search head). Add an account with the vendor API key, set the proxy if needed, then create an input.

USAGE
- `sourcetype=hackerone:report`: reports.
- Default interval: 5 minutes for event logs, 1 hour for analytics.

CONFIGURATION
Configuration page (Splunk add-on standard): Account (secrets are stored encrypted in Splunk), Proxy (used by every outbound request), Logging (log level).

SUPPORT
Developer supported: ali.zemour@gmail.com

## License

Apache-2.0. Bundled libraries keep their own license.
