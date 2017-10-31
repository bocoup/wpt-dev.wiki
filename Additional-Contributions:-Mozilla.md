**[web-platform-tests](https://github.com/w3c/web-platform-tests/)**

ID        | Type | Title        | Created | Status
----------|------|--------------|---------|--------
[5040](https://github.com/w3c/web-platform-tests/pull/5040) | Patch | Test cleanup, coverage improvement, HTML 7.1 Browsing Context  | 2017-03-03 | Merged
[5105](https://github.com/w3c/web-platform-tests/pull/5105) | Patch | Extend Test Coverage for `top`, `parent` HTML 7.1.1 Nested Browsing Contexts | 2017-03-09 | Merged
[5131](https://github.com/w3c/web-platform-tests/pull/5131) | Patch | HTML: Add tests for auxiliary-browsing-contexts (7.1.2) | 2017-03-13 | Merged
[5145](https://github.com/w3c/web-platform-tests/pull/5145) | Patch | HTML: Expand test coverage: default, `_blank` browsing context names | 2017-03-14 | Merged
[5150](https://github.com/w3c/web-platform-tests/pull/5150) | Patch | HTML: Extend Test Coverage for _parent named browsing context (7.1.5) | 2017-03-15 | Merged
[5233](https://github.com/w3c/web-platform-tests/pull/5233) | Patch | HTML: test coverage 7.1.5: `_top`, `_self`, existing contexts | 2017-03-27 | Merged
[5306](https://github.com/w3c/web-platform-tests/pull/5306) | Patch | HTML: Add tests for tokenization of noopener window.open feature | 2017-03-31 | Merged
[5390](https://github.com/w3c/web-platform-tests/pull/5390) | Patch | HTML: Add tests for optional `window.open` position, size features | 2017-04-05 | Merged

**Firefox**

ID        | Type | Title        | Created | Status
----------|------|--------------|---------|--------
[1353466](https://bugzilla.mozilla.org/show_bug.cgi?id=1353466) | Report | Window opened with window.open, `noopener` feature cannot close itself | 2017-04-04 | New
[1350858](https://bugzilla.mozilla.org/show_bug.cgi?id=1350858) | Report | window.opener returns the wrong browsing context after window.open(url, '_parent') _(opened by Simon Pieters based on tests in [WPT PR 5150](https://github.com/w3c/web-platform-tests/pull/5150))_ | 2017-03-27 | Assigned

**Chromium**

ID        | Type | Title        | Created | Status
----------|------|--------------|---------|--------
[702178](https://bugs.chromium.org/p/chromium/issues/detail?id=702178) | Report | Named browsing context `_blank` should not be case-sensitive | 2017-03-16 | Fixed
[702188](https://bugs.chromium.org/p/chromium/issues/detail?id=702188) | Report | Named browsing context `_parent` should not be case-sensitive | 2017-03-16 | Merged into [702178](https://bugs.chromium.org/p/chromium/issues/detail?id=702178), fixed
[705646](https://bugs.chromium.org/p/chromium/issues/detail?id=705646) | Report | _top, _self browsing contexts should not be case-sensitive | 2017-03-27 | Merged into [702178](https://bugs.chromium.org/p/chromium/issues/detail?id=702178), fixed

**Webkit**

ID        | Type | Title        | Created | Status
----------|------|--------------|---------|--------
[169747](https://bugs.webkit.org/show_bug.cgi?id=169747) | Report | _blank / _self / _parent / _top browsing context names should be case-insensitive | 2017-03-16 | Fixed
[169467](https://bugs.webkit.org/show_bug.cgi?id=169467) | Report |  iframe `window.parent` should return null when iframe element removed | 2017-03-10 | New


**Edge**

ID        | Type | Title        | Created | Status
----------|------|--------------|---------|--------
[14320545](https://developer.microsoft.com/en-us/microsoft-edge/platform/issues/14320545/) | Report | All navigations from onunload handlers should be disallowed | 2017-10-20 | Assigned

