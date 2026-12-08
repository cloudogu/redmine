# Release Notes

Below you will find the release notes for the Redmine Dogu. 

Technical details on a release can be found in the corresponding [Changelog](https://docs.cloudogu.com/en/ecosystem/operations-manual/dogus/redmine/changelog).

## [Unreleased]

## [v7.0.0-6] - 2026-11-23
### Security
- Fix vulnerability [GHSA-34m4-m9fh-gqp5](https://github.com/advisories/GHSA-34m4-m9fh-gqp5) (ruby2shell) in Ruby


## [v7.0.0-5] - 2026-10-21
### Added
- The support for personal access tokens (PATs) was enabled.

## [v7.0.0-4] - 2026-09-12
### Security
- Fixed vulnerability [CVE-2026-56854](https://nvd.nist.gov/vuln/detail/CVE-2026-56854)

## [v7.0.0-3] - 2026-09-10
### Added
- The dogu now offers an optional MCP plugin (`plugins/redmine_mcp`, disabled by default), which can be enabled via the dogu configuration.

## [v7.0.0-2] - 2026-09-01
### Changed
- The documentation of old version was removed. References to Classic CES were replaced by MN CES.

## [v7.0.0-1] - 2026-08-14
### Changed
* The dogu now offers [Redmine v7.0.0](https://www.redmine.org/projects/redmine/wiki/Changelog_7_0#700-2026-06-30).

## [v6.1.3-2] - 2026-07-24
### Fixed
* Redmine is now usable in air-gap environments again.

## [v6.1.3-1] - 2026-07-02
### Changed
* The dogu now offers [Redmine v6.1.3](https://www.redmine.org/projects/redmine/wiki/Changelog_6_1#613-2026-06-15).

## [v6.1.1-10] - 2026-06-24
### Changed
- Replace Redmine theme PurpleMine2 with Opale.

## [v6.1.1-9] - 2026-06-19
### Changed
- Updated PurpleMine2 version.

## [v6.1.1-8] - 2026-05-06
### Security
- Fixed Vulnerability [CVE-2026-31789](https://avd.aquasec.com/nvd/cve-2026-31789)

## [v6.1.1-6] - 2026-03-27
### Security
- Fixed Vulnerability [CVE-2026-22184](https://avd.aquasec.com/nvd/cve-2026-22184)

## [v6.1.1-5] - 2026-02-24
### Fixed
- [#185] Fixed inter dogu https communication with self sigend certificates

## [v6.1.1-4] - 2026-02-18
### Security
* Fixed CVE-2025-61732 and CVE-2025-68121

## [v6.1.1-3] - 2026-02-02
### Fixed
* Sometimes emails were sent when temporary administrator account were created. This confused
  the administrators, as they couldn't tell if it was a security issue. We now use
  one internal administrator account that is created only once, instead of creating and deleting
  a new one every time the system starts. This should reduce the number of these emails.

## [v6.1.1-2] - 2026-01-29

### Security
- [#178] fixed [cve-2025-15467](https://avd.aquasec.com/nvd/2025/cve-2025-15467/)

## [v6.1.1-1] - 2026-01-22
### Changed
* The dogu now offers Redmine version 6.0.6. You can find the Redmine release notes [here](https://www.redmine.org/projects/redmine/wiki/Changelog_6_1#611-2026-01-05)

## [v6.0.6-3] - 2025-11-25
### Fixed
* Robustness of deletion process for temporary admins improved.
  * In Error Cases the temporary admin accounts were not properly deleted during a previous start attempt.
    * While the connected Configuration Key indicated that the admin account was not deleted yet.
    * Additional attempts at deleting this temporary account would fail and prevent proper Dogu Startup.
    * This Error was fixed with this Release.

## [v6.0.6-2] - 2025-09-19
### Changed
* We have only made technical changes. You can find more details in the changelogs.

## [v6.0.6-1] - 2025-08-22
### Changed
* The dogu now offers Redmine version 6.0.6. You can find the Redmine release notes [here](https://www.redmine.org/projects/redmine/wiki/Changelog_6_0#606-2025-07-07)

## [v5.1.8-4] - 2025-11-27
### Fixed
* Robustness of deletion process for temporary admins improved.
    * In Error Cases the temporary admin accounts were not properly deleted during a previous start attempt.
        * While the connected Configuration Key indicated that the admin account was not deleted yet.
        * Additional attempts at deleting this temporary account would fail and prevent proper Dogu Startup.
        * This Error was fixed with this Release.
    * Backport for Version 5

## [v5.1.8-3] - 2025-08-06
### Changed
* We have only made technical changes. You can find more details in the changelogs.

## [v5.1.8-2] - 2025-06-11
### Added 
*  Added additional config parameters rack/params_limit and rack/bytesize_limit.
* ``rack/params_limit`` increases the limit of parameters in requests to Redmine
  * Attention: Requests with a large number of parameters can take a very long time. During this time, the function of the Redmine dogu is restricted for all users.
* ``rack/bytesize_limit`` increases the limit of parameters in requests to Redmine
  * Attention: Large requests can take a very long time. During this time, the function of the Redmine dogu is restricted for all users.

## [v5.1.8-1] - 2025-05-13
### Changed
* The dogu now offers Redmine version 5.1.8. You can find the Redmine release notes [here](https://www.redmine.org/projects/redmine/wiki/Changelog_5_1)

## [v5.1.6-3] - 2025-04-28
### Changed
- Usage of memory and CPU was optimized for the Kubernetes Mutlinode environment.

## [v5.1.6-2] - 2025-04-04
* We have only made technical changes. You can find more details in the changelogs.

## [v5.1.6-1] - 2025-02-17
* The dogu now offers Redmine version 5.1.6. You can find the Redmine release notes [here](https://www.redmine.org/projects/redmine/wiki/Changelog_5_1#516-2025-01-29).
* This version ensures multinode compatibility by avoiding deletion of the "default_data" configuration key. You can find more details in the changelogs.

## [v5.1.4-3] - 2025-02-17
* the version 5.1.6-1 was released under a wrong version. This version was withdrawn and re-released under the now correct version.

## [v5.1.4-2] - 2025-01-09
* Configuration keys of the ecosystem which handle global password policies are also applied to Redmine.
  * This means that the same password policies that apply to CES users will also apply to internal Redmine users.

## [v5.1.4-1] - 2024-12-16
* The Dogu now offers the Redmine version 5.1.4. The release notes of Redmine can be found [here](https://www.redmine.org/projects/redmine/wiki/Changelog_5_1#514-2024-11-03).

## 5.1.3-4
We have only made technical changes. You can find more details in the changelogs.

## 5.1.3-3
* Cloudogu's own sources are relicensed from MIT to the AGPL 3.0-only.

## 5.1.3-2
* Fix of critical CVE-2024-41110 in library dependencies. This vulnerability could not be actively exploited, though.

## 5.1.3-1

* The Dogu now offers the Redmine version 5.1.2. The Redmine release notes can be found [here](https://www.redmine.org/projects/redmine/wiki/Changelog_5_1#512-2024-06-XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX_REPLACE_ME).
* This version deprecates the original Markdown format "Markdown" in favor of the more common Markdown format "CommonMark Markdown (Github-flavored)".
   - For new installations, `CommonMark Markdown (github-flavoured)` is now the default formatter
   - Although the old formatter can still be used, administrators of previous Redmine versions should be prepared to change their projects:
      - Underlined text (`_underline_`) is no longer supported as such and will be displayed _italicized_ instead
      - The [Github documentation](https://docs.github.com/de/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) has information on most of the supported _Github-flavored Markdown_ formatting (the one in Redmine does not use the latest formatting such as _Alerts_)
   - Other formatters are not affected by this change

## 5.0.8-1

* The Dogu now offers the Redmine version 5.0.8. The release notes of Redmine can be found [here](https://www.redmine.org/projects/redmine/wiki/Changelog_5_0#508-2024-03-04).
* In the past it happened that [changes from the user management](https://classic-docs.cloudogu.com/en/usermanual/usermgt/documentation/#synchronization-of-accounts-and-groups) were not updated in Redmine after a login of the affected user. The bug has been fixed in this version.
