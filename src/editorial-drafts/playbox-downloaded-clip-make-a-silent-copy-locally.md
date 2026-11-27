---
title: "Make a Silent Copy of a Downloaded Playbox Clip"
description: "Write a separate video-only file, inspect its streams and confirm the intended copy opens before sharing it."
publishDate: "2026-12-25"
updatedDate: "2026-11-27"
category: "Practical Guides"
readTime: "2 min read"
answer: "Write a separate video-only file, inspect its streams and confirm the intended copy opens before sharing it."
keywords: ["Make a Silent Copy of a Downloaded Playbox Clip","How can I remove sound from a downloaded personal clip and keep the original"]
accent: "blue"
sources:
  - name: "Playbox Terms of Use"
    url: "https://www.playbox.com/terms-and-conditions"
  - name: "FFmpeg documentation: Streamcopy and stream selection"
    url: "https://ffmpeg.org/ffmpeg.html"
  - name: "ffprobe documentation: stream and format entries"
    url: "https://ffmpeg.org/ffprobe.html"
---

Export a second file that contains the video stream alone. Turning down the player changes what you hear during preview. Inspecting the export tells you what another player can receive.

This example starts with a local MP4 you are entitled to edit. Playbox requires uploads to depict the adult uploader as the only subject and to be supported by the necessary rights. The editing steps below run on your local file after download.

<img src="/assets/editorial-playbox-downloaded-clip-make-a-silent-copy-locally.webp" alt="Fictional editor at a display with headphones beside a mounted film frame." width="1672" height="941" loading="lazy" decoding="async" style="max-width:100%;height:auto;" />

The headphones and mounted frame represent playback sound and the image you want to keep.

## Copy the picture without encoding it again

With FFmpeg installed, use a new output filename and choose the first video stream.

~~~sh
ffmpeg -n -i "original.mp4" -map 0:v:0 -c:v copy -an "silent-copy.mp4"
ffprobe -v error -show_entries stream=codec_type -of csv=p=0 "silent-copy.mp4"
~~~

On a synthetic 12-second H.264/AAC clip, the output listed a single video stream. Both files had 288 video frames and the same decoded video hash. The sample was generated locally with a test pattern and a tone.

## Open the separate copy

Look for a single video line in the probe result. Open the new file in your intended player and check the expected action. The mapping selects one picture stream, so choose the intended stream explicitly if your source has more than one. Retain the original if you might need its soundtrack later.
