There is a ``celerybeat`` running every day at:
* EST Timezone (Estern Standard Time) UTC -5
* EDT Timezone (Eastern Daylight Time) UTC -4

[more datails](https://gitlab.cern.ch/ai/it-puppet-hostgroup-inspire/blob/qa/code/templates/inspire/invenio.production_inv3.cfg#L149-153).

## How to check harvest?

The easiest way to check harvest is by accessing [https://inspire-prod-grafana.web.cern.ch](https://inspire-prod-grafana.web.cern.ch/d/zNOxtuFmz/crawling?orgId=1). There is also an alert from ``grafana`` which sends a message on [Zulip](http://inspirehep.zulipchat.com) at ``ops/harvest`` topic.
