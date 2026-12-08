# badapple

Plays the *Bad Apple!!* video as ASCII art in your terminal.

The repository already contains the extracted frames, so you can play it right away. The scripts that produced them are included too, in case you want to regenerate the frames for a different terminal size.

## Requirements

- Python 3 with `numpy` and `Pillow` (`pip install -r requirements.txt`)
- `ffmpeg` (only to regenerate frames)
- `bash` and `tput` (only to regenerate frames)
- A terminal at least **156 columns x 40 rows** for the committed frames (see [Terminal size](#terminal-size)). A terminal with 24-bit colour is only needed if you generate frames with `--color`.

## Play

```bash
python3 play.py
```

`play.py` uses only the Python standard library, so nothing needs to be installed just to play.

Options:

| Option | Meaning |
| --- | --- |
| `--dir DIR` | Directory with the ASCII frames (default `ascii_frames`) |
| `--fps N` | Override the frame rate stored in `DIR/fps.txt` (the committed frames use 15) |
| `--loop` | Repeat until you press Ctrl+C |

Press Ctrl+C to stop. The cursor is restored on exit.

## How the frames are generated

There are three steps. Run them from the repository root, in a terminal of the size you want the video to fill.

1. **Extract frames** with `script.sh`:

   ```bash
   ./script.sh input.mp4 [fps]      # fps defaults to 15
   ```

   `ffmpeg` scales each frame to the current terminal size (`tput cols` by `tput lines` minus one line) and writes `frames/frame_00001.png`, ... together with `fps.txt`, `cols.txt` and `rows.txt`. The video is stretched to fill the terminal, it does not keep its aspect ratio. **The script deletes the existing `frames/` directory first.**

2. **Convert the frames to text** with `ftoascii.py`:

   ```bash
   python3 ftoascii.py [--frames-dir frames] [--out-dir ascii_frames] [--edge-threshold 120] [--color]
   ```

   Each pixel becomes one character. Bright and dark areas use a brightness ramp (`Q`, a dithered `b`/`y`, `.`, space), and pixels on an edge (Sobel gradient above `--edge-threshold`) use a glyph chosen by edge strength and direction. `--color` adds 24-bit ANSI colour from the original pixel. The metadata files are copied to the output directory. Output is written to `ascii_frames/frame_00001.txt`, ...

3. **Play** with `play.py` as above.

Existing files in `ascii_frames/` are not removed by step 2, so if you regenerate with different settings, delete the old directory first to avoid stale frames.

## Terminal size

Each text frame is exactly `cols x rows` characters, taken from the terminal that was used when the frames were extracted. The committed frames are 156 x 40 (`ascii_frames/cols.txt` and `rows.txt`). If your terminal is smaller, lines wrap and the picture is garbled. Either enlarge the window (or reduce the font size) or regenerate the frames in a terminal of your size. A terminal larger than the frames works fine, the picture is drawn in the top-left corner.

## Files

| Path | Purpose |
| --- | --- |
| `input.mp4` | Source video (480x360, about 3 min 39 s) |
| `script.sh` | Step 1, frame extraction with ffmpeg |
| `ftoascii.py` | Step 2, PNG to ASCII text conversion |
| `play.py` | Step 3, terminal player |
| `frames/` | Extracted PNG frames (generated) |
| `ascii_frames/` | ASCII text frames played by `play.py` (generated) |
