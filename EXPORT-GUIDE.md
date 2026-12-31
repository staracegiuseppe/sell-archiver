# How to export calls, recordings and documents from Zendesk Sell

Zendesk Sell is retired on **August 31, 2027**. Zendesk deletes your data after that date, or after your subscription ends if that comes first.

[Zendesk's own export](https://support.zendesk.com/hc/en-us/articles/9591462550042-Announcing-the-retiring-of-Zendesk-Sell) covers leads, contacts, deals, notes, tasks and smart lists. It does not cover activity history, appointments, emails, call logs or documents.

Some of that can still be saved through the Sell API.

| Data | Zendesk's export | Sell API |
|---|---|---|
| Leads, contacts, deals, notes, tasks | Yes | Yes |
| Call logs | No | Yes, `GET /v2/calls` |
| Call recordings | No | Yes, `GET /v2/calls/:id/recording.mp3` |
| Document files | No | Yes, `GET /v2/documents` |
| Emails | No | Not in the Core API: keep the connected mailbox |
| Past appointments | No | Not in the Core API: keep the connected calendar |

## Before you start

1. Find your subscription end date. It may come before August 2027.
2. Use an administrator's access token. Other users may not see every record.
3. Run Zendesk's own export too, and keep both copies.

## Save the call log

```bash
curl "https://api.getbase.com/v2/calls?page=1&per_page=100" \
  -H "Authorization: Bearer ACCESS_TOKEN" -H "Accept: application/json"
```

Increase `page` until you get an empty list. Keep `resource_type` and `resource_id`: they tell you which lead or contact each call belongs to.

## Save the recordings

Each call can have a `recording_url`. In [this Zendesk community thread](https://community.zendesk.com/platform-and-developer-18/zendesk-sell-recording-url-returns-401-unauthorized-when-trying-to-download-recording-8392), two people report that opening it directly returns `401 Unauthorized`. The [Calls documentation](https://developer.zendesk.com/api-reference/sales-crm/resources/calls/) also describes an endpoint that takes your access token:

```bash
curl "https://api.getbase.com/v2/calls/CALL_ID/recording.mp3" \
  -H "Authorization: Bearer ACCESS_TOKEN" -o "CALL_ID.mp3"
```

Try it on one call first. Then save the audio itself, not just the link.

## Save the documents

Documents are listed per lead, contact or deal:

```bash
curl "https://api.getbase.com/v2/documents?resource_type=deal&resource_id=DEAL_ID" \
  -H "Authorization: Bearer ACCESS_TOKEN" -H "Accept: application/json"
```

Each result has a `download_url` that expires after 90 minutes, so download each file right after listing it. Don't send your access token to that address.

## Check the result

- Compare the number of calls and documents with what you see in Sell.
- Open a few recordings and files.
- Don't cancel Sell until the copy is checked.

## Prefer not to script it?

I'm building [Sell Archiver](https://staracegiuseppe.github.io/sell-archiver/), a read-only tool that does these steps and creates searchable offline pages. It has only run against a simulated account, so I'm looking for one Sell administrator to test it for free. [Open an issue](https://github.com/staracegiuseppe/sell-archiver/issues/new) if you're interested. Please don't post customer data or your token.

*Independent project, not affiliated with Zendesk. Based on Zendesk's documentation as of December 31, 2026; the commands have not been run on a live account.*
