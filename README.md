# 3D ASCII Christmas Tree

Interactive 3D ASCII Christmas tree renderer with a procedural festive soundtrack synthesizer and 9:16 split-screen MP4 reel exporter.

## Requirements

- Python 3.10+ (for Python 3.14, use `pygame-ce`)
- `numpy`
- `pygame-ce` (or `pygame`)
- `imageio-ffmpeg`
- `opencv-python` (optional, enables faster multi-scale bloom)

## Installation

```bash
python -m pip install numpy pygame-ce imageio-ffmpeg opencv-python
```

## Usage

### Interactive Window

```bash
python christmas_tree.py
```

Controls:
- `Space`: Pause / resume
- `R`: Restart animation and music
- `Left` / `Right`: Scrub backward / forward by 1 second
- `S`: Save screenshot to `output/`
- `Esc` or `Q`: Quit

### Export 9:16 Reel Video (MP4)

```bash
python christmas_tree.py --export
```

Default output path: `output/christmas_tree_reel.mp4`.

### CLI Options

| Flag | Default | Description |
| :--- | :--- | :--- |
| `--author` | `@cfs.ascii` | Bottom-left signature handle |
| `--message` | `M E R R Y   C H R I S T M A S   2 0 2 6` | Holiday greeting text |
| `--fps` | `30` | Target frames per second |
| `--no-loop` | `False` | Hold on the final frame instead of looping |
| `--export [MP4]` | `None` | Export 9:16 split-screen MP4 reel |
| `--res` | `1080p` | Export resolution (`1080p` or `720p`) |
| `--duration` | `20.0` | Export duration in seconds |
| `--theme` | `last_christmas` | Built-in soundtrack (`last_christmas` or `traditional`) |
| `--audio PATH` | `None` | Custom audio/video track (`.mp3`, `.m4a`, `.wav`, `.mp4`) |
| `--audio-start` | `0.0` | Start offset in seconds for `--audio` |
| `--no-audio` | `False` | Disable audio playback or export silent MP4 |

### Examples

```bash
# Fast 720p export with traditional soundtrack
python christmas_tree.py --export --res 720p --theme traditional

# Custom handle and greeting
python christmas_tree.py --author "@yourhandle" --message "MERRY CHRISTMAS"
```
