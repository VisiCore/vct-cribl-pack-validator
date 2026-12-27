---
name: cribl-pack-standards
description: >-
  Use when building, changing, reviewing, or publishing a Cribl Pack, or
  writing its README or release notes. Applies Cribl's Packs Publication
  Standards and nothing else.
---

# Cribl Pack Standards

Read Cribl's page first: [Packs Publication Standards][standards]. If it
differs from this skill, follow the page. If you can't open it, apply this
checklist.

Cribl rejects a Pack that misses a requirement. For the format of each file,
follow the [VisiCore pack template][template]: its [README][readme],
[Pipeline][pipeline], and [Routes][routes].

Cribl's own model Packs are [Syslog Pre-processing][syslog] for Stream and Edge,
and [Palo Alto Networks Traffic][palo-alto] for Search.

## Stream and Edge Packs

### Sources and Destinations

- [ ] A Pack with a Source or Collector also includes its Destination. Many of
      Cribl's own recent Packs send events to the Worker Group's Routes instead.
- [ ] The README lists the Sources and any Destinations inside.
- [ ] The README tells users which global Route to add: a filter for the Pack's
      events, the `passthru` Pipeline, and their Destination. Cribl's page asks for
      a warning against selecting the Pack itself there. This covers it.

### Routes

- [ ] At least one Route besides the default Route.
- [ ] Each filter matches only the data its Pipeline handles. It is never `true`.
- [ ] Each data type has its own Route and Pipeline, with matching names.
- [ ] Each Route has a short description of the data it matches.
- [ ] The default Route uses only `main`, `devnull`, or `passthru`.

### Pipelines

- [ ] At least one Pipeline of the Pack's own.
- [ ] Built-in Pipelines are unchanged: `apache_sample_pipeline`, `devnull`,
      `main`, `passthru`, and `prometheus_metrics`.
- [ ] Each Pipeline starts with a Comment Function that sums up all of it.
- [ ] Each Function Group starts with a Comment Function that sums up the group.
- [ ] Every Function has a Description, Comments included.
- [ ] The sample events show that the Functions do what the Comment says.

### Sample files

- [ ] At least one file for each Pipeline, named so the match is obvious.
- [ ] 20 or more events in each file. Cribl recommends 100 or more.
- [ ] No expiration date.
- [ ] No personal data, customer data, or customer hostnames.
- [ ] Every file works on a clean installation of the Pack.

## Search Packs

- [ ] Lookup files hold no sensitive data.
- [ ] Lookups are referenced as `pack(<pack_id>).<lookup_file_name>`.
- [ ] Datatypes are included where the data needs parsing.

## All Packs

### Files and settings

- [ ] Only regular files and folders. No symbolic links.
- [ ] Pack ID: unique, lowercase, with hyphens, without the word "pack".
- [ ] Display name: readable, with spaces and the vendor's own spelling, without
      `cc-` or `cribl-`.
- [ ] Version: SemVer, `0.1.0` or higher. Beta quality is `0.9.0`.
- [ ] Description: one or two sentences that say why to use the Pack.
- [ ] Author: a name, a company, or `Name - Company`.
- [ ] Data types and use cases: all that apply. Count what the Pack does, not
      what the vendor's API does before it.
- [ ] Tags and a logo: optional, but recommended.

### README

- [ ] Clear, correct English, with no text that looks like a placeholder.
- [ ] Product names spelled exactly as their owners spell them. This also
      applies to settings and comments.

| Section | Must hold |
| --- | --- |
| About this Pack | The benefits first, then what the Pack does and which product it is for |
| Deployment | Every step until it runs: filters, Sources, Destinations, Functions, Lookups. For Search: Dataset Provider, Dataset, Datatype, Macros |
| Upgrades | Optional. What to watch for when upgrading a changed copy |
| Release Notes | `Version 1.2.0 - 2022-07-11`, then bullets. Newest first. The top version equals the Pack's version. The first one says `Initial release` |
| Contributing to the Pack | A way to contribute that works today |
| License | The name of a public license, with a link |

## Test and publish

1. Export the Pack as a `.crbl` file.
2. Import it into a fresh Cribl environment and go through this checklist.
3. Sign in to the [Cribl Marketplace][marketplace]. On **Packs**, select
   **Publish Pack**, then **Upload Pack Binary**.
4. Select the file and submit it. The Pack's owner must accept the Developer
   Terms.
5. Wait for the answer from `packs@cribl.io`. It usually takes a week or more.

[marketplace]: https://marketplace.cribl.io/
[palo-alto]: https://marketplace.cribl.io/packs/cribl-search-palo-alto-networks-traffic
[pipeline]: https://github.com/VisiCore/vct-visicore-pack-template/blob/main/default/pipelines/vct_example/conf.yml
[readme]: https://github.com/VisiCore/vct-visicore-pack-template/blob/main/README.md
[routes]: https://github.com/VisiCore/vct-visicore-pack-template/blob/main/default/pipelines/route.yml
[standards]: https://docs.cribl.io/stream/packs-standards/
[syslog]: https://marketplace.cribl.io/packs/cribl-syslog-input
[template]: https://github.com/VisiCore/vct-visicore-pack-template
