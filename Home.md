#### Table of Contents
- [How does CleanLinks work?](#how-does-cleanlinks-work)
   - [Request types](#request-types)
   - [Embedded URL detection](#embedded-url-detection)
   - [Rules and tracking parameters removal](#rules-and-tracking-parameters-removal)
   - [Every other key is a regular expression matching the URL’s path](#every-other-key-is-a-regular-expression-matching-the-urls-path)
- [What to do when a website is broken](Whitelisting#what-to-do-when-a-website-is-broken)
   - [1. Whitelist the URL](Whitelisting#1-whitelist-the-url)
   - [2. Consider contributing the cleaning/whitelisting rule](Whitelisting#2-consider-contributing-the-cleaningwhitelisting-rule)
- [CleanLinks interface](Interface)
   - [CleanLinks popup](Interface#cleanlinks-popup)
   - [CleanLinks settings](Interface#cleanlinks-settings)

# How does CleanLinks work?

CleanLinks protects your private life, by automatically detecting and skipping redirect pages, that track you on your way to the link you really wanted. Tracking parameters (e.g. utm\_\* or fbclid) are also removed.

You can [test the current (master) link cleaning code online][3].



## Request types

CleanLinks analyses and cleans your browser’s requests [before they leave the browser][1], except for javascript requests
which are cleaned at the moment they are clicked.

At this stage, it can distinguish between 3 types of requests:

1. top-level requests, which are the websites that are opened and typically correspond to links that clicked inside or
   outside of the browser.
2. other requests, which are initiated by the website to load resources: scripts, images, iframes, etc.
3. [header redirects][2], which happen when a website issues a 30x to send you from one location to the next. In this case we
   can clean the destination to which we are redirected.

## Embedded URL detection

We automatically detect embedded URLs, which are used either:
1. when websites report your current URL, or
2. when websites bring you to an intermediate page to track you and then redirect you to their destination.

These requests are then respectively dropped (we could also consider removing the query parameter containing the current URL)
and redirected to the embedded URL.

- Plain embedded URL <http://www.foobar.com/track=ftp://gnu.org> ➠ <ftp://gnu.org/>
- Base 64-encoded URL: <http://example.com/aHR0cDovL3d3dy5nb29nbGUuY29t> ➠ <http://www.google.com>
- javascript URL: `javascript:window.open('http://somesite.com')` ➠ <http://somesite.com/>

CleanLinks has rules, which allow to specify which uses of embedded URLs are legitimate and whitelist those, i.e. not
redirect them. A typical example is a login page with a `?redirectUrl=` parameter to specify where to go once the login is
successful.

**CleanLinks will break some websites** and you will need to manually whitelist these URLs for them to work. This can be done
easily via the menu from the CleanLinks icon.

## Rules and tracking parameters removal

CleanLinks’ rules also list further tracking parameters (e.g. utm\_\*) to remove, or rewrites to perform in the URL’s path.

For maximum privacy, rules are maintained and editable locally (with decent defaults distributed in the add-on).

### CleanLinks rules structure

The default rules are available [as a json file][4] and can be exported or imported from the [CleanLinks
settings](Interface#cleanlinks-settings).

Rules are stored per domain hierarchically.

#### The `actions` key specifies which actions to perform

There are currently 4 types of actions.

1. Remove parameters
2. Whitelist parameters (overrides any parameter removal, inherited or not).
   This means embedded URLs are also allowed in the matched parameter, without causing the intermediate page to be skipped.
3. Replace in URL path
4. Whitelist URL path (overrides any URL path rewrites, inherited or not)
   This means embedded URLs are also allowed in the URL path, without causing the intermediate page to be skipped.

#### Keys starting with `.` match domain parts

For example, with the rules `{.org: {actions: {set1}, .mozilla: {actions: {set2}}}}`
- The rules in {set1} are applied to all websites with the top-level domain `.org`
- The rules in {set2} are applied to all websites of the domain `mozilla.org`, or subdomains thereof (.e.g. `www.mozilla.org`
  and `addons.mozilla.org`).

### Every other key is a regular expression matching the URL’s path
    the actions key displays which cleaning actions to take.
    The import/export function is more meant for backing up your rules set than to edit them manually.
