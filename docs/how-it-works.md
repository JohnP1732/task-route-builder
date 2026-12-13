# How it works

The tool is one HTML file with no server and no outside services. It reads the pasted text, builds Google Maps links, and saves its state in the browser.

## Reading the email

The reader looks for labelled lines. Each label is matched at the start of a line, ignoring capitalization, and the value is everything after the colon.

| Label | Becomes | Notes |
|---|---|---|
| `Task Number:` | Task number | Kept exactly as written, including the two-letter prefix |
| `Date:` | Date | Shown as written, not reformatted |
| `Arrival Time:` | Start time | Treated as the task start time |
| `Where:` | Location 1 and Location 2 | Split as described below |
| `Hands:` | Hands | Who's working the job |

A blank value (for example `Date:` with nothing after it) leaves the field empty and outlines it in red.

### Splitting two locations

When a task has two stops, the email joins them with the word "to":

```
Where: 100 First St, Houston, TX 77001 to 200 Second St, Houston, TX 77002
```

The reader splits on the first " to " that comes right after a ZIP code, so a street name containing "to" isn't split by mistake. If there's no ZIP, it splits on " to " followed by a street number. If neither matches, the whole value goes into Location 1.

### When there's no `Where:` label

If the pasted text has no `Where:` line, the reader looks for anything shaped like a US address ending in a state and ZIP, and uses the first two it finds.

## Building the links

Each leg uses the Google Maps directions link format:

```
https://www.google.com/maps/dir/?api=1&origin=ORIGIN&destination=DESTINATION&travelmode=driving
```

Addresses are URL-encoded. On a phone, these links open the Google Maps app if it's installed.

| Leg | Origin | Destination |
|---|---|---|
| 1 | Start choice (see below) | Location 1 |
| 2 | Location 1 | Location 2 |
| 3 | Location 2, or Location 1 if there's no second stop | Saved home |

The start choice sets Leg 1's origin:

- **Home:** the saved home address
- **Other address:** the typed address
- **Current location:** no origin at all. When a Maps link has no origin, Maps starts from the phone's current location.

## The arrive-by time

```
Arrive by = start time − parking cushion
```

The start time is read from formats like `6:30 PM`, `6 PM`, `6:30pm` and `18:30`. The cushion is set in Home settings (15 minutes by default).

Google Maps links can't include a departure or arrival time, so the tool shows the time and the driver sets **Arrive by** in Maps. Maps then accounts for live traffic, which a fixed estimate couldn't.

## What's saved, and when

The page uses the browser's local storage with three keys:

| Key | Holds | Cleared by |
|---|---|---|
| `trr.home` | Home address | Saving a new one, or clearing the browser's site data |
| `trr.cushion` | Parking cushion minutes | Saving a new value |
| `trr.job` | Pasted text, fields, start choice, whether routes were built | **End task** |

The job is saved on every change, so a reload brings back the same page, routes included.

## Share and email buttons

**Share** uses the phone's built-in share menu. **Email draft** uses a `mailto:` link with the summary in the body. Both are hidden when the page is shown inside another site's frame, where browsers block them. **Copy all** works everywhere.

## Limits

- Built around the task email format seen so far. A different layout may need fields filled in by hand.
- US addresses only for the fallback reader.
- No support yet for more than two stops.
