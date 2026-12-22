# Learning Log

## 23 December 2026

### Tools

- **FFmpeg:** A command-line tool for handling audio and video.
- **qrencode:** A command-line utility for generating QR codes from text.

### Commands that worked

```bash
# FFmpeg
ffmpeg -i n.mp4 -vframes 1 f-1.jpg
ffmpeg -i n.mp4 n.gif
ffmpeg -i n.mp4 -t 3 n3.gif
ffmpeg -i n.mp4 -t 3 -vf "fps=10, scale=320:-1" n3fs.gif

# qrencode
qrencode -o hello.png 'Hello, Light!'
qrencode -o github.png 'https://github.com/light-at-nst/worksheet13a'
```

### What broke and what fixed it

1. Zsh interpreted `!` as a history expansion character. Fixed by escaping it or using single quotes.
2. Provided wrong file extension. Fixed when the provided file extension was corrected.

### Five-step method

1. What is this for?
2. Find the shape.
3. Run the smallest thing that works.
4. Change exactly one thing.
5. Break it on purpose.

### What I'd like to try next

Experiment with additional QR code options, such as changing its size and error correction level.
