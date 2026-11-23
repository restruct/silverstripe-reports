# silverstripe/reports: CMS 6 without silverstripe/cms

*Maintained by [Restruct](https://github.com/restruct). If this fork saves you time, you can [support ongoing maintenance](https://github.com/sponsors/restruct).*

This is a temporary fork of [silverstripe/silverstripe-reports](https://github.com/silverstripe/silverstripe-reports) for CMS 6 projects that run framework and admin without `silverstripe/cms`. Upstream `6.x` requires `silverstripe/cms`, although only two of its reports need pages ([silverstripe/silverstripe-reports#230](https://github.com/silverstripe/silverstripe-reports/issues/230)). This fork is upstream `6.3.1` plus the fix proposed in [silverstripe/silverstripe-reports#255](https://github.com/silverstripe/silverstripe-reports/pull/255), and changes nothing else. The package name stays `silverstripe/reports`.

What the fix does:

- `silverstripe/cms` moves from `require` to `suggest` (and `require-dev`).
- Without cms, the site-wide content report, the broken external links report, `admin/externallinks` and `CheckExternalLinksTask` switch themselves off. `admin/reports` loads and lists the reports that do not need pages, such as the users, groups and permissions report.
- With cms installed, nothing changes.

> **What to expect from this fork**
>
> - **One fix only.** The fork carries #255 and nothing else. Feature requests and other bug fixes belong upstream.
> - **Security fixes.** If upstream releases a security fix for reports before #255 ships, the fork is rebased onto that release and tagged again (`6.3.x-p1`).
> - **Retired when upstream releases #255.** Then remove the repository entry below and go back to a normal `silverstripe/reports` constraint. The fork may be archived after that.
> - **Not affiliated with or endorsed by Silverstripe.** The fix is ours; do not report problems with this fork to Silverstripe. Found a vulnerability in Silverstripe's code? Report it to [security@silverstripe.org](mailto:security@silverstripe.org). In this fork's change? Email [dev@restruct.nl](mailto:dev@restruct.nl).

## Quick start

Add the fork to the project's `composer.json` and pin the patch tag exactly, so later upstream releases (which do not have the fix yet) are not picked over it:

```json
"repositories": [
    {"type": "vcs", "url": "https://github.com/restruct/silverstripe-reports", "only": ["silverstripe/reports"]}
],
"require": {
    "silverstripe/reports": "6.3.1-p1"
}
```

Then run `composer update silverstripe/reports`, and `composer why silverstripe/cms` to see whether anything else still pulls cms in.

---

# Reports

[![CI](https://github.com/silverstripe/silverstripe-reports/actions/workflows/ci.yml/badge.svg)](https://github.com/silverstripe/silverstripe-reports/actions/workflows/ci.yml)
[![Silverstripe supported module](https://img.shields.io/badge/silverstripe-supported-0071C4.svg)](https://www.silverstripe.org/software/addons/silverstripe-commercially-supported-module-list/)

## Installation

```sh
composer require silverstripe/reports
```

## Introduction

This module contains the API's for building Reports that are displayed in the
Silverstripe backend.

There are also a few CMS reports that comes out of the box:

- A "Users, Groups and Permissions" report allowing administrators to get a quick overview of who has access to the CMS.
- A "Site-wide content report" report allowing CMS users to get a quick overview of content across the site.
- An "External broken links report" allowing users with permissions to track broken external links.

> [!NOTE]
> Note that for the "External broken links report" to show up you must install [`symbiote/silverstripe-queuedjobs`](https://github.com/symbiote/silverstripe-queuedjobs).
>
> The "Site-wide content report" and the "External broken links report" report on pages, so they only show up if [`silverstripe/cms`](https://github.com/silverstripe/silverstripe-cms) is installed.

## Troubleshooting

The reports section will not show up in the CMS if:

 * There are no reports to show
 * The logged in user does not have permission to view any reports

For large datasets, the reports section may take a long time to load, since each report is getting a count of the items it contains to display next to the title.

To mitigate this issue, there is a cap on the number of items that will be counted per report. This is set at 10,000 items by default, but can be configured using the `limit_count_in_overview` configuration variable. Setting this to `null` will result in showing the actual count regardless of how many items there are.

```yml
SilverStripe\Reports\Report:
  limit_count_in_overview: 500
```
Note that some reports may have overridden the `getCount` method, and for those reports this may not apply.

## Included reports

This module comes with a few customisable reports out of the box. Details on how to customise these reports can be found in the [documentation] section(./docs/en/index.md).

## Links ##

 * [License](./LICENSE)
