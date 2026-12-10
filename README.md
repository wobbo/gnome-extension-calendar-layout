# Wobbo Calendar Layout v1.0

A GNOME Shell 48 extension that improves the calendar and notification menu with a customizable two-column layout.

<img width="350" alt="image" src="https://github.com/user-attachments/assets/41e18a7e-5b74-4781-8b48-f0923b4b0e41" /><img width="350" alt="image" src="https://github.com/user-attachments/assets/7da46632-9f46-4b75-9ce1-957729e990cd" />

## Features

- Fixed-width, two-column (50/50) layout.
- Reorder cards with press-and-hold drag and drop; positions are saved.
- Open GNOME Calendar on the selected date, or request a new appointment on an empty day.
- Native weather, optional world clocks, notifications and media cards.
- Media artwork retains its original aspect ratio.
- Automatic menu resizing and scrolling.

## Installation

Download `wobbo-calendar-layout@wobbo.org-v1.0.zip` and run the following command from the download directory:

```bash
wget https://github.com/wobbo/gnome-extension-calendar-layout/releases/download/v1.1/wobbo-calendar-layout@wobbo.org-v1.1.zip
gnome-extensions install --force wobbo-calendar-layout@wobbo.org-v1.1.zip
```

Log out and back in, then enable the extension:

```bash
gnome-extensions enable wobbo-calendar-layout@wobbo.org
```

## Compatibility

GNOME Shell 48 (Wayland), including Raspberry Pi OS and Debian 13 GNOME installations on ARM64 and AMD64. No additional daemon or patched GNOME Calendar is required.

## License

See the LICENSE file included in the original extension archive.
