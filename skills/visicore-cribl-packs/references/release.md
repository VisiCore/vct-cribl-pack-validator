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

[template]: https://github.com/VisiCore/vct-visicore-pack-template
