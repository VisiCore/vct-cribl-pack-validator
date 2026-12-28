# Samples

- Capture each event from the pack's own Source with **Capture** set to
  **Before the pre-processing Pipeline**. Do not write or reshape events by hand.
- Add a sample from each later stage that the pack uses:

  | The pack has a | Also capture |
  | --- | --- |
  | Pre-processing Pipeline | **Before the Routes** |
  | Post-processing Pipeline | **Before the post-processing Pipeline** |

- Replace only personal and machine details, including every serial number. Use
  one fixed, obviously fake value in the same format: `example-user`,
  `example-mac`, `192.0.2.10`, `2001:db8::10`, `00:00:5e:00:53:01`, or an
  all-zero UUID. Do not use tokens such as `<USER>`.
- Publicly available sample events are fine too, if their license lets you share
  them. Copy them as-is, and replace only people's names and email addresses.
  Name the source and its license in the README, and put the license text in
  `data/licenses/`.
- Remove `__metadata`. Edge itself adds node details there, so the pack can't
  rename it.
- Ship one file for each Pipeline, with 20 to 100 events for each Source.
