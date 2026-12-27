# Pack Releases

The [pack template][template] holds the shared release workflow, and every
Pack calls it. Raise the version in `package.json` on `main`, and the workflow
publishes the release with its `.crbl` file.

The workflow can also upload each new release to Cribl's Dispensary. This is off
until a person sets the repository variable `PUBLISH_TO_DISPENSARY` to `true`.

A person makes the 1.0.0 release and every later major release.

[template]: https://github.com/VisiCore/vct-visicore-pack-template
