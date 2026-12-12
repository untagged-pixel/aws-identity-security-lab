# CloudTrail Identity Investigation Queries

Read-only queries for identity events. Every query answers one question:
*who changed their own access, and did they use MFA to do it?*

## Event names that matter

| Event | Why it matters |
| --- | --- |
| `ConsoleLogin` | Console auth. `additionalEventData.MFAUsed` is the tell. |
| `AssumeRole` | Cross-principal movement. Compare to the trust policy conditions. |
| `CreateAccessKey` | Long-lived credential creation. Common persistence step. |
| `CreateLoginProfile` | Turns a key-only identity into one that can log in. |
| `UpdateLoginProfile` | Password reset on an existing identity. |
| `AttachUserPolicy` / `PutUserPolicy` | Direct privilege grant, bypassing groups. |
| `DeactivateMFADevice` | Often precedes everything above. |
| `CreateUser` / `AddUserToGroup` | New identity or group-based escalation. |

## Queries

Failed console logins without MFA, last 7 days:

```sh
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=ConsoleLogin \
  --start-time "$(date -u -d '7 days ago' +%FT%TZ)" \
  --query 'Events[?contains(CloudTrailEvent, `"MFAUsed":"No"`)].[EventTime,Username]' \
  --output table
```

Access key creation across the window:

```sh
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=CreateAccessKey \
  --query 'Events[].[EventTime,Username,CloudTrailEvent]' --output json
```

Policy attached directly to a user rather than a group:

```sh
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=AttachUserPolicy \
  --query 'Events[].[EventTime,Username,CloudTrailEvent]' --output json
```

Role assumptions, to check the MFA condition actually held:

```sh
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=AssumeRole \
  --query 'Events[].[EventTime,CloudTrailEvent]' --output json
```

## Reading the output

`CloudTrailEvent` is a JSON string. The fields worth extracting:

- `userIdentity.arn` — who acted
- `userIdentity.sessionContext.attributes.mfaAuthenticated` — `"false"` is the finding
- `requestParameters` — what changed
- `sourceIPAddress` — console or API, and from where

## Triage order

1. `DeactivateMFADevice` — if present, everything after it is suspect.
2. `CreateAccessKey` — persistence that survives a password reset.
3. `AttachUserPolicy` / `PutUserPolicy` — scope of the grant.
4. `AssumeRole` — whether the grant was used.

## Normal vs suspicious

Normal: key creation by a CI principal, `AssumeRole` with `mfaAuthenticated: true`,
policy attaches by a known admin, all from stable source addresses.

Suspicious: a human principal creating a key at an odd hour, `mfaAuthenticated: false`
on an `AssumeRole` that requires MFA, a policy attach to the actor's own user, and any
of the above immediately following `DeactivateMFADevice`.

## Caveats

`lookup-events` covers 90 days. Beyond that, query the trail in Athena.

`ConsoleLogin` events are regional and can appear duplicated across regions in
multi-region trails. Deduplicate on `eventID`.
