## 0.2.3

- **No change to the integration.** The automatic tests now use Home Assistant's own test package
  (`pytest-homeassistant`) in place of `pytest-homeassistant-custom-component`, which has been discontinued. They
  run against the current Home Assistant (2026.12) again, and the habluetooth pin is gone.

## 0.2.2

- **No change to the integration.** The automatic tests now keep habluetooth below version 10. Version 10
  removed something Home Assistant's test tools patch before every test, so every test run failed.

## 0.2.1

- **No list of old names pops up after adding.** The name box offers the things you've added before only once
  something's typed in it. Before, the box emptied and kept focus after Add, and some browsers then showed every
  name ever used under it.

## 0.2.0

- **Where from? lists the places you've used**, the busiest first, so the same shop doesn't end up on the list
  under two names. Typing narrows the list to the closest places (the typed part in bold); a tap, or the arrow keys
  and Enter, picks one. It replaces the browser's own suggestions, which some browsers and the companion app
  didn't show.
- **A place is matched however it's typed**: case, spaces and punctuation don't count, so "woolies" is Woolies and
  "on-line" is Online. Text that's nearly a place you have (a typo like "Wooolies", or "Woolworths" with Woolies on
  the list) or part of one isn't made a new place by Add: the closest place goes in
  the box with "Did you mean Woolies?", and Add again uses it. **New place** in the list, or **Use "…" as a new
  place** under the box, keeps what was typed. The From box when changing a thing works the same way.
- **Places side by side line up**: on a wide card, the first place in the second column sat a little higher than
  the first.

## 0.1.1

- **The count strip fits a narrow space**, such as an overlay on a picture: under 240 px wide it drops the arrow
  (it's still a link) and gives the count the room, and a count too long for the space ends in an ellipsis instead
  of running into the edge.

## 0.1.0

First release.
