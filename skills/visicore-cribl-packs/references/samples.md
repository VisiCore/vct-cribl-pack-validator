# Samples

- Capture each event from the Pack's own Source with **Capture** set to
  **Before pre-processing Pipeline**. Do not write or reshape events by hand.
- Replace only personal and machine details, including every serial number. Use one fixed, obviously fake
  value in the same format: `example-user`, `example-mac`, `192.0.2.10`,
  `2001:db8::10`, `00:00:5e:00:53:01`, or an all-zero UUID. Do not use tokens
  such as `<USER>`.
- Publicly available sample events are fine too. Copy them as-is, and replace only
  people's names and email addresses.
- Remove `__metadata`. Edge adds node details there.
- Ship one file for each Pipeline, with 20 to 100 events for each Source.
