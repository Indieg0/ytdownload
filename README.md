# ytdownload

A tiny interactive shell script for downloading YouTube videos (MP4) and music (MP3) to your Downloads folder.

**Documentation:** enable [GitHub Pages](https://pages.github.com/) from the `/docs` folder to publish the full setup guide.

## Quick start

```bash
# Install yt-dlp (macOS)
brew install yt-dlp ffmpeg

# Install the script
mkdir -p ~/bin
curl -fsSL -o ~/bin/ytdownload https://raw.githubusercontent.com/YOUR_USERNAME/ytdownload/main/ytdownload
chmod +x ~/bin/ytdownload
export PATH="$HOME/bin:$PATH"

# Run
ytdownload "https://www.youtube.com/watch?v=VIDEO_ID"
```

See the [full documentation](docs/index.html) for Linux, Windows, and troubleshooting.

## License

MIT
