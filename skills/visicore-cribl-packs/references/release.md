# Pack Releases

The [pack template][template] holds the shared release workflow, and every
Pack calls it. Raise the version in `package.json` on `main`, and the workflow
publishes the release with its `.crbl` file.

A person makes the 1.0.0 release and every later major release.

[template]: https://github.com/VisiCore/vct-visicore-pack-template
