This page documents contributions we've made to the Web Platform Tests
infrastructure over the course of our involvement there.

**[`wdclient` WebDriver client library](https://github.com/w3c/wdclient/)**

ID        | Type | Title        | Created | Status
----------|------|--------------|---------|--------
[2](https://github.com/w3c/wdclient/pull/2) | Patch | Implement `Client#send_raw_request` | 2017-01-27 | Merged
[4](https://github.com/w3c/wdclient/pull/4) | Patch | Correct requests issued for window-related cmds | 2017-02-03 | Merged
[6](https://github.com/w3c/wdclient/pull/6) | Patch | Correct URI for window-related session commands | 2017-02-07 | Merged
[7](https://github.com/w3c/wdclient/pull/7) | Patch | Correct URIs for script-related commands | 2017.02.13 | Merged

**[web-platform-tests](https://github.com/w3c/web-platform-tests/)**

ID        | Type | Title        | Created | Status
----------|------|--------------|---------|--------
[4537](https://github.com/w3c/web-platform-tests/pull/4537) | Patch | add documentation strings to classes and methods in check_stability.py | 2017-01-13 | Merged
[4546](https://github.com/w3c/web-platform-tests/pull/4546) | Patch | remove releases method from GitHub class in check_stability.py | 2017-01-17 | Merged
[4566](https://github.com/w3c/web-platform-tests/pull/4566) | Patch | make travis directories dynamic | 2017-01-19 | Merged
[4651](https://github.com/w3c/web-platform-tests/pull/4651) | Patch | Add owner-agnostic stability commenter. | 2017-01-30 | Merged
[4652](https://github.com/w3c/web-platform-tests/pull/4652) | Patch | mute commit log in travis build - fixes #4635 | 2017-01-30 | Merged
[4679](https://github.com/w3c/web-platform-tests/pull/4697) | Patch | Truncate data written to logs in C.I. environment | 2017-02-01 | Merged
[4745](https://github.com/w3c/web-platform-tests/pull/4745) | Patch | Sort stability test results by execution order | 2017-02-06 | Merged
[4809](https://github.com/w3c/web-platform-tests/pull/4809) | Patch | fix check_stability script to work without TRAVIS_REPO_SLUG env var | 2017-02-13 | Submitted
[4916](https://github.com/w3c/web-platform-tests/pull/4916) | Patch | Raise stability errors to be visible in PR comments | 2017-02-17 | Merged
[4944](https://github.com/w3c/web-platform-tests/pull/4944) | Patch | [service-workers] Correct test cleanup logic | 2017-02-21 | Submitted
[4987](https://github.com/w3c/web-platform-tests/pull/4987) | Patch | Stability script: reimplement support for timeouts | 2017-02-22 | Merged
[4989](https://github.com/w3c/web-platform-tests/pull/4989) | Patch | Stability script: guard against overridden streams | 2017-02-22 | Submitted
[4998](https://github.com/w3c/web-platform-tests/pull/4998) | Patch | show list of errors on inconsistent tests | 2017-02-23 | Merged
[5231](https://github.com/w3c/web-platform-tests/pull/5231) | Patch | Add sauce labs capability | 2017-03-27 | Submitted

**[Web Platform Tests Tools](https://github.com/w3c/wpt-tools/)**

ID        | Type | Title        | Created | Status
----------|------|--------------|---------|--------
[159](https://github.com/w3c/wpt-tools/pull/159) | Patch | Validate existence of test reference files | 2017-02-03 | Submitted
[161](https://github.com/w3c/wpt-tools/pull/161) | Patch | Runner: Improve UI during manifest generation | 2017-02-06 | Submitted
[163](https://github.com/w3c/wpt-tools/issues/163) | Report | `sslutils` cannot be used in the presence of environment variables that contain Unicode | 2017-02-09 | Submitted
[165](https://github.com/w3c/wpt-tools/pull/165) | Patch | Improve certificate re-generation heuristic | 2017-02-15 | Submitted
[166](https://github.com/w3c/wpt-tools/pull/166) | Patch | [wptserve] Forward keyword args to spawned process | 2017-02-17 | Merged

**[Web Platform Tests JavaScript "Harness"](https://github.com/w3c/testharness.js)**

ID        | Type | Title        | Created | Status
----------|------|--------------|---------|--------
[240](https://github.com/w3c/testharness.js/pull/240) | Patch | Fail in the presence of duplicate test names | 2017-02-07 | Submitted

**[wptrunner](https://github.com/w3c/wptrunner)**

ID        | Type | Title        | Created | Status
----------|------|--------------|---------|--------
[243](https://github.com/w3c/wptrunner/pull/243) | Patch | Add Sauce Labs support to wptrunner | 2017-03-27 | Merged

**[prbuildbot](https://github.com/w3c/prbuildbot/): (created by Bocoup based on some prior art from jgraham)**

ID        | Type | Title        | Created | Status
----------|------|--------------|---------|--------
[7](https://github.com/w3c/prbuildbot/pull/7) | Patch | fix commenting bug in prbuildbot | 2017-02-03 | Merged
[8](https://github.com/w3c/prbuildbot/pull/8) | Patch | do not remove duplicate log lines | 2017-02-06 | Merged
[9](https://github.com/w3c/prbuildbot/pull/9) | Patch | add links to log comments | 2017-02-09 | Merged
[10](https://github.com/w3c/prbuildbot/pull/10) | Patch | add w3c 3-clause BSD license | 2017-02-09 | Merged
[11](https://github.com/w3c/prbuildbot/pull/11) | Patch | remove payload logging | 2017-02-16 | Merged
[13](https://github.com/w3c/prbuildbot/pull/13) | Patch | fix duplicate comments resulting from single-lining travis environment variables | 2017-03-23 | Merged
[14](https://github.com/w3c/prbuildbot/pull/14) | Patch | sync format_title change with adding sauce to check_stability script | 2017-03-27 | Submitted
[15](https://github.com/w3c/prbuildbot/pull/15) | Patch |  comment on lint errors in build | 2017-04-03 | Submitted


