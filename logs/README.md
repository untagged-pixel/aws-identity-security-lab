# Log Capture

The lab needs CloudTrail writing before anything here is worth running.

## Trail requirements

- Multi-region trail, organisation-wide if the account is in an org
- Management events: read and write
- S3 object-level events on `lab-artifacts`, write only
- Log file validation enabled
- 90 days retention in S3, matching `lookup-events`

## What to export

Never commit raw logs.

```sh
aws cloudtrail lookup-events --lookup-attributes ... --output json > logs/raw.json
jq '[.Events[] | {time: .EventTime, user: .Username, event: .EventName}]' logs/raw.json > logs/trimmed.json
```

`trimmed.json` is safe to commit. `raw.json` is not - it carries ARNs with the real
account ID and source addresses.
