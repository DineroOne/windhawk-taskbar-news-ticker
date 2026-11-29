# Taskbar News Ticker

A [Windhawk](https://windhawk.net/) mod that shows scrolling news headlines in the free space of the Windows taskbar.

![Illustration of the news ticker](screenshot.png)

*The image above is an illustration.*

## Features

- Headlines from RSS feeds with colored source and category labels
- BBC, Al Jazeera, France 24 and DW set up by default
- Your own sources, each with any number of feed URLs
- Starts after the last taskbar icon and ends before the system tray
- Shuffle, newest first, and a "last N hours" filter
- Pause on the first and last headline
- Arrow buttons that fade in on hover
- Adjustable speed, font, label size and spacing

## Mouse controls

| Action | Result |
|---|---|
| Hover | Pause and show the arrow buttons |
| Click an arrow | Previous or next headline |
| Left click a headline | Open the article in the browser |
| Right click | Scroll back to the first headline |
| Middle click | Refresh the feeds |

## Installation

1. Install [Windhawk](https://windhawk.net/).
2. In Windhawk, choose **Create a new mod**.
3. Replace the template with the contents of [`taskbar-news-ticker.wh.cpp`](taskbar-news-ticker.wh.cpp).
4. Click **Compile Mod** and enable the mod.

## Main settings

| Setting | Default |
|---|---|
| Scroll speed (px per second) | 50 |
| Font size | 17 |
| Label size (%) | 75 |
| Spacing between news (px) | 12 |
| Delay on first and last headline (seconds) | 2 |
| Newest first | On |
| Show news from the last (hours) | 12 |
| Shuffle | On |
| Refresh interval (minutes) | 5 |

## Compatibility

Tested on Windows 10.

## Limitations

- Only the primary taskbar is supported.
- The ticker is hidden when there is not enough free space and while a full screen app is active.

## News content

The mod downloads only the RSS feeds listed in its settings. Headlines and articles belong to their publishers. This project is not affiliated with or endorsed by BBC, Al Jazeera, France 24, DW, Microsoft or Windhawk.

## License

MIT
