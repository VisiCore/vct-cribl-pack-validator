# Acme Audit Logs

## About this Pack

See who changed what in Acme Cloud, minutes after it happens. This Pack collects
audit events from the Acme Audit API v1 and sends each one as a single JSON
event, ready to search.

## Deployment

You need an Acme Cloud administrator and Cribl Stream.

1. In Acme Cloud, create an API token with the `audit.read` scope.
2. In your Worker Group, open **Processing > Packs** and add the Pack.
3. In the Pack, open **Knowledge > Variables** and set these two:

   | Variable | Value |
   | --- | --- |
   | `acme_url` | The address of your Acme Cloud site, such as `https://eu1.acme.example` |
   | `acme_token` | The API token. Cribl encrypts it |

4. Open **Sources > Collectors > REST > in_acme_audit** and select
   **Run > Preview**. You should see recent audit events.
5. Turn on the Collector's schedule.
6. Commit and deploy.

The Pack includes one Collector and no Destination. Its events go to your Worker
Group's Routes, so one of those must send them to your Destination. Don't also
select the Pack as a Pipeline in a Worker Group Route: its events would be
processed twice.

## Upgrades

Your variables stay when you use **Upgrade** on the Packs page. Changes to
Routes and Pipelines may not. See [Upgrade an Existing Pack][upgrade].

## Release Notes

### Version 1.1.0 - 2026-11-03

- Collects failed sign-ins too
- Fixes the time of events that Acme Cloud sends without a time zone

### Version 1.0.0 - 2026-09-14

- Initial release

## Contributing to the Pack

To contribute to the Pack, please connect with us on
[Cribl Community Slack](https://cribl-community.slack.com/). You can suggest new
features or offer to collaborate.

## License

This Pack uses the following license:
[Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0).

[upgrade]: https://docs.cribl.io/stream/packs/#upgrading
