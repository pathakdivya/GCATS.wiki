Images, videos, and audio files can be mixed in one session.

### Images

Images are displayed for the configured image duration. With `original`, the
image keeps its native aspect ratio and is scaled down only when necessary.

<img width="960" height="600" alt="Image" src="https://github.com/user-attachments/assets/011249cc-4847-412a-9388-c4cf21af6bbd" />


### Videos

Videos are decoded by `ffpyplayer`. Embedded audio is played with the video,
and frames are paced using their presentation timestamps.

<img width="960" height="600" alt="video" src="https://github.com/user-attachments/assets/9846e2d6-059a-4101-b8aa-167b87c9c9bb" />


### Audio

Audio-only stimuli play through `ffpyplayer`. The upper area of the screen
contains the affect grid; a progress bar appears below it.

<img width="960" height="600" alt="audio" src="https://github.com/user-attachments/assets/2aa739c4-4352-4a88-967c-ceab23b16e91" />


## Media rectangle

The selected aspect ratio is fitted inside the configured inner margins. The
rating overlay is centered on the resulting media rectangle rather than on the
full screen. 

<img width="960" height="600" alt="overlay" src="https://github.com/user-attachments/assets/7cbc4dcc-fab7-49ef-9f08-21b3ae00ed8c" />

The summary phase retains the same rectangle and margins.

<img width="960" height="600" alt="summary" src="https://github.com/user-attachments/assets/f24a3e7f-0d97-481d-a100-86dfd134e92f" />
