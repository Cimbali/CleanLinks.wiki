# CleanLinks interface

:bulb: Tooltips show useful help in all the interfaces. Display them by hovering the mouse on question marks ![][question] and buttons.

## CleanLinks popup

The popup is opened by clicking the toolbar icon and looks like this:

![Annotated screenshot of the popup][popup_legend]

The toolbar icon, popup title (1), and CleanLinks logo in the top left corner of the popup (2) indicate whether the add-on is
active ![][32] or inactive ![][32-off] in this tab.

The popup’s center show the history of cleaned links (3) with original links, followed by cleaned links.
These are prefixed with ► when redirected end ❌ when cancelled.

Filters (4) (5) are shown as boxes in the top part of the popup, allow to filter the history of cleaned links that is displayed
below (3). There are 2 types of filters
- Link type ((4), see [Request types](Home#request-types)). When enabled, show in the history requests that are respectively:
   - ![][clicked] pages opened in the top-level frame − most likely clicked from within or outside of the browser ;
   - ![][request] document-initiated requests − typically resources such as scripts and images ;
   - ![][header] header redirects.


- Action type (see [embedded URLs](Home#embedded-url-detection) and [parameter removal](Home#rules-and-tracking-parameters-removal)).
  When enabled, show in the history requests that have been cleaned respectively:
   - ![][skip] by skipping intermediate pages straight to the embedded URL ;
   - ![][remove] by removing parameters ;
   - ![][replace] by rewriting (search + replace) the URL path ;
   - ![][javascript] by removing a javascript function.

Clicking a cleaned link in the history selects it (6). This is marked by a blue border on the left, and the link text is
wrapped to be displayed in full.
On each link, the cleaning actions are displayed as follows:
- <span style="text-decoration: line-through; color: #c11;">Parameters or parts of the path removed of the URL</span>
- <span style="text-decoration: underline; color: green;">Parts of the path inserted into the URL</span>
- <span style="background-color: rgba(230, 230, 230, 0.5);">Whitelisted parts of the URL, left untouched</span>
- <span style="text-decoration: underline overline; color: #38c;">Location of the detected embedded URL</span>

:bulb: You can copy selected a dirty/clean link pair by using Ctrl + C (resp. Cmd + C on macOS).

Buttons on the bottom (7) perform various actions:
- Non-link related actions:
   - ![][onoff] Toggle (enable/disable) the add-on for this tab.
   - ![][trashcan] Empty the displayed history of cleaned links (6)
   - ![][refresh] Refresh the page

- Actions based on the selected link:
   - ![][shield-1] Whitelist once: loads the URL without cleaning it at all.
   - ![][shield-check] Add to whitelist: adds the parameter (or path) with the embedded URL to the whitelist to allow it.
   - ![][shield-x] Remove parameter: adds the parameter (or path) with the embedded URL to the rules to remove it.
   - ![][shield-edit] Edit rules: open the settings page with the selected link pre-populated for modification.

## CleanLinks settings

:construction: This section is still being written. Please refer to the help tooltips that appear when hovering question marks
![][question] and buttons.

> :warning: Rules need to be saved after being modified

- Greyed items are inherited from parent rules.
- To counter-act a greyed out item, either:
  - add the same item to the whitelist of the rule you’re editing − this overrules the removals, or
  - go to the parent rule (listed above the rules editing and above the add/save/erase buttons − in general the global rule `*.*`).



[1]: https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/webRequest/onBeforeRequest
[2]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Location
[3]: https://cimbali.github.io/CleanLinks/
[4]: https://github.com/Cimbali/CleanLinks/blob/master/add-on/data/rules.json

[popup_legend]: https://i.imgur.com/NIbHRNM.png

[32-off]: https://cimbali.github.io/CleanLinks/icons/32-off.png
[32]: https://cimbali.github.io/CleanLinks/icons/32.png
[clicked]: https://cimbali.github.io/CleanLinks/icons/clicked.svg
[disabled]: https://cimbali.github.io/CleanLinks/icons/disabled.png
[header]: https://cimbali.github.io/CleanLinks/icons/header.svg
[javascript]: https://cimbali.github.io/CleanLinks/icons/javascript.svg
[onoff]: https://cimbali.github.io/CleanLinks/icons/onoff.svg
[question]: https://cimbali.github.io/CleanLinks/icons/question.svg
[refresh]: https://cimbali.github.io/CleanLinks/icons/refresh.svg
[remove]: https://cimbali.github.io/CleanLinks/icons/remove.svg
[replace]: https://cimbali.github.io/CleanLinks/icons/replace.svg
[request]: https://cimbali.github.io/CleanLinks/icons/request.svg
[settings]: https://cimbali.github.io/CleanLinks/icons/settings.svg
[shield-1]: https://cimbali.github.io/CleanLinks/icons/shield-1.svg
[shield-check]: https://cimbali.github.io/CleanLinks/icons/shield-check.svg
[shield-edit]: https://cimbali.github.io/CleanLinks/icons/shield-edit.svg
[shield-x]: https://cimbali.github.io/CleanLinks/icons/shield-x.svg
[skip]: https://cimbali.github.io/CleanLinks/icons/skip.svg
[trashcan]: https://cimbali.github.io/CleanLinks/icons/trashcan.svg
