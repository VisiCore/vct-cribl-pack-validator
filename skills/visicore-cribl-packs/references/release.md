# Pack Releases

The [pack template][template] holds the shared release workflow, and every
pack calls it. Raise the version in `package.json` on `main`, and the workflow
publishes the release with its `.crbl` file.

The workflow can also upload each new release to Cribl's Dispensary. This is off
until a person sets the repository variable `PUBLISH_TO_DISPENSARY` to `true`.

Before 1.0.0, the README's Release Notes hold one entry. It has the current
version and date, `Initial release`, and one line for each main function. Update
that entry with each release. From 1.0.0 on, add an entry for each release.

A person makes the 1.0.0 release and every later major release.

## Upgrades

An upgrade doesn't change the Sources that people cloned or turned on. When a
Route, or a Function's filter, needs a new field, events from an old clone skip
it without an error.

From 1.0.0 on, when a release adds, changes, or removes a field in a Source,
list it in the README's Upgrades section. Say what to change in each clone.
Before you release, test the upgrade with a clone from the last version. Before
1.0.0, the README has no notes about earlier versions.

[template]: https://github.com/VisiCore/vct-visicore-pack-template
