# Media and Display

Images, videos, and audio files can be mixed in one session.

### Images

Images are displayed for the configured image duration. With `original`, the
image keeps its native aspect ratio and is scaled down only when necessary.

### Videos

Videos are decoded by `ffpyplayer`. Embedded audio is played with the video,
and frames are paced using their presentation timestamps.

### Audio

Audio-only stimuli play through `ffpyplayer`. The upper area of the screen
contains the affect grid; a progress bar appears below it.

## Media rectangle

The selected aspect ratio is fitted inside the configured inner margins. The
rating overlay is centered on the resulting media rectangle rather than on the
full screen. The summary phase retains the same rectangle and margins.
