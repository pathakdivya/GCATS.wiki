Complete the setup pages in the following order:

1. **Startup** — verify packages and connect the gamepad.

<img width="660" height="450" alt="startup" src="https://github.com/user-attachments/assets/6b008faa-c12c-40cd-9afd-c401937ab2a6" />

2. **Participant** — enter the Rater's details. We shall be calling the raters as Participants from now on. Fields include participant ID, session details, Age (optional) and Gender. 

<table width="100%">
<tr>
<td width="50%"><img src="https://github.com/user-attachments/assets/ee28a92c-e643-41a8-9358-6ba56feb83a5" /></td>
<td width="50%"><img src="https://github.com/user-attachments/assets/79f7b803-8dca-4f4b-8cf6-204727605ed9"/></td>
</tr>
</table>

3. **Stimuli** — choose the Stimuli that needs to be rated. Options include either one file or a folder. The software will automatically read the type (video, audio or images) and display the media length beside. Post this loading of stimuli, experimentors can choose the display settings from a preset menu in each field. _Presentation Order_ is the sequence in which you need the stimuli to be displayed, options include `random` and `sequential`. _Image Duration_ is only relevant for image type stimuli, this field is editable as text or use the arrows to increase or decrease the values. _Media Aspect Ratio_ choose between the avaiable aspect ratios which are calculated after the _Inner Margins_ are substracted from the full screen dimensions. So the software reads the full screen dimensions and after that equally substracts the inner margins and then in the chosen aspect ratio, draws the media rendering box. This box is where the stimuli will play. 

<table width="100%">
<tr>
<td width="50%"><img src="https://github.com/user-attachments/assets/0e375e35-9bc5-4e92-a68c-47a0bde3dff4" /></td>
<td width="50%"><img src="https://github.com/user-attachments/assets/4725eb00-ebe6-4953-8583-87df6c3835fa"/></td>
</tr>
</table>

4. **Protocol** — choose gaps, rating mode, and summary timing.
5. **Configuration** — set the rating scale, sampling, appearance, and labels.
6. **Controls** — select the thumbstick and confirmation button.
7. **Dead-zone** — measure resting stick position and jitter.
8. **Check** — verify stick direction and cursor movement.

The session then runs fullscreen. Press **Escape** to stop early; data already
written by the logger is retained.

## Rating modes

- **Continuous** records the changing rating during stimulus playback.
- **Summary** records one confirmed rating.
- **Continuous and summary** records both.

Summary ratings can be collected before or after the stimulus. The summary
question can be customized in Configuration.
