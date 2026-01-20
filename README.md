# OSRS Music Shuffler

A standalone HTML music player for Old School RuneScape that lets you shuffle and play your unlocked music tracks without opening the wiki.

## Features

- **RuneLite WikiSync Integration** - Enter your RSN to automatically load your unlocked tracks via the WikiSync plugin
- **Shuffle Play** - Shuffle all tracks or just your unlocked ones
- **Offline Mode** - Download tracks to browser storage for offline playback
- **Save to Disk** - Export tracks as individual .ogg files or as a ZIP archive
- **Search & Filter** - Find tracks by name, filter by unlocked/locked/downloaded
- **Import/Export** - Backup and restore your unlocked track list
- **Autoplay & Loop** - Continuous playback with optional looping
- **No Installation** - Just a single HTML file, open it in your browser

## Usage

1. Download `osrs-music-player.html`
2. Open it in your browser
3. Enter your RuneScape name and click "Look up" to load your unlocked tracks
4. Click "Shuffle Unlocked" to start playing

### Requirements for WikiSync Lookup

- [RuneLite](https://runelite.net/) client
- WikiSync plugin enabled (it's on by default)
- Log in to the game at least once with WikiSync active

Your unlocked tracks sync automatically when you play the game.

## Saving Tracks to Disk

### Chrome / Edge
Click "Save Unlocked to Folder" and select a destination folder. Tracks are saved as individual `.ogg` files.

### Firefox / Other Browsers
Firefox doesn't support the File System Access API. Use "Download Unlocked as ZIP" instead, which downloads all tracks in a single `.zip` file.

## Browser Compatibility

| Feature | Chrome/Edge | Firefox | Safari |
|---------|-------------|---------|--------|
| Basic playback | ✅ | ✅ | ✅ |
| WikiSync lookup | ✅ | ✅ | ✅ |
| Browser storage | ✅ | ✅ | ✅ |
| Save to folder | ✅ | ❌ | ❌ |
| ZIP download | ✅ | ✅ | ✅ |

## How It Works

- Track list is fetched from the [OSRS Wiki API](https://oldschool.runescape.wiki/api.php)
- Audio streams directly from `oldschool.runescape.wiki/images/`
- Unlocked tracks are fetched from the [RuneLite WikiSync API](https://sync.runescape.wiki/)
- Downloaded tracks are stored in IndexedDB (browser storage)
- Your settings and unlocked list are saved in localStorage

## Credits

- Music and track data from the [Old School RuneScape Wiki](https://oldschool.runescape.wiki/)
- WikiSync integration via [RuneLite](https://runelite.net/)
- ZIP functionality powered by [JSZip](https://stuk.github.io/jszip/)

## License

This is a fan project. Old School RuneScape is a trademark of Jagex Ltd. All music is property of Jagex Ltd.

The code itself is released under MIT - do whatever you want with it.

## FAQ

**Q: Why can't it find my player?**
A: Make sure WikiSync is enabled in RuneLite and you've logged in recently. The data syncs when you log in.

**Q: How much space do the downloads use?**
A: All 800+ tracks are roughly 500-700MB total. Unlocked tracks for most players will be less.

**Q: Can I use this on mobile?**
A: It works on mobile browsers, but downloading to disk isn't supported. Browser storage works fine.

**Q: The track list is empty or shows only a few tracks?**
A: The wiki API might be temporarily unavailable. Refresh the page to try again.
