#### Table of Contents
- [How does CleanLinks work?](#how-does-cleanlinks-work)
   - [Request types](#request-types)
   - [Embedded URL detection](#embedded-url-detection)
   - [Rules and tracking parameters removal](#rules-and-tracking-parameters-removal)
   - [Every other key is a regular expression matching the URL’s path](#every-other-key-is-a-regular-expression-matching-the-urls-path)
- [What to do when a website is broken](#what-to-do-when-a-website-is-broken)
   - [1. Whitelist the URL](#1-whitelist-the-url)
   - [2. Consider contributing the cleaning/whitelisting rule](#2-consider-contributing-the-cleaningwhitelisting-rule)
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
settings](#cleanlinks-settings).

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


## What to do when a website is broken

Occasionally, CleanLinks will break websites, because the [embedded URL detection](#embedded-url-detection) is automatic, and
a legitimate use case might be missing from the rules.

> :warning: Please keep in mind that CleanLinks always has been (and will remain for the foreseeable future) for advanced
> users − that can tolerate sites breaking occasionally, and fixing them. Think uMatrix more than uBlock Origin.  Making good
> default rules has to be a community effort. Even if I wanted, I couldn’t possibly keep up with all the websites.  This
> CleanLinks allows rules to be edited directly, without needing to wait for a rules or add-on update.

Is there a website that is not working anymore? Maybe reloading infinitely? Here’s what you can do:

### 1. Whitelist the URL

1. Open the CleanLinks menu by clicking on the toolbar button ![toolbar button][32],
2. Select the problematic link in the history,
   > :bulb: To reduce the potential candidates, click the trash icon ![trash icon][trashcan] to empty the list,
   > then the reload button ![trash icon][refresh] to reload the page.
3. To either allow or remove this embedded URL at all following times this link is loaded, respectively
   - click the “Whitelist Embedded URL” button ![whitelist icon][shield-check], or
   - click the “Remove Embedded URL” button ![blacklist icon][shield-x].


> :bulb: Alternately, you can also
> - manually edit the rule in the preferences. The edit rule button ![][shield-edit] opens the preferences with the editor
>   pre-populated with the selected link.
> - allow the link to be loaded once without any cleaning, by using the Whitelist once button ![][shield-1]
> - allow all the requests on the page to be loaded without cleaning, by toggling the add-on off ![][onoff], refreshing the page
>   ![][refresh], and toggling the add-on back on ![][onoff] after the page has loaded.

### 2. Consider contributing the cleaning/whitelisting rule

> :warning: This is important as CleanLinks has no telemetry at all, not even anonymous.

Do you think the website is used by many people, or could be useful to the wider community as a default rule?
Please open an issue and I’ll try to integrate it. What I need to know is:

- on which pages does the problem happen?
- which parameters should be removed or whitelisted for the website to work?

:bulb: You can search for the rule by filtering by website in CleanLink’s configuration page, or in the rules file that you can
export from that page.

:bulb: You can copy a dirty/clean link pair from the CleanLinks popup by selecting it and using Ctrl + C (resp. Cmd + C on
macOS).
