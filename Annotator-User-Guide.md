## Application overview

Video demo: [https://www.youtube.com/watch?v=nwANvyMx-Wg](https://www.youtube.com/watch?v=nwANvyMx-Wg)

### Login


Login pages allow the user to authenticate to the website.<br />
There is currently no sign in feature: users are created by the website administrators, who send the credentials to the campaign manager or to the users.

![Login screen capture](https://github.com/Project-OSmOSE/osmose-app/assets/150901577/6d6db633-188a-4d70-8d9c-cedfc2e3efb1)

### Navigation

For data management pages, a menu area is displayed on the left side of the page. It gives access to Datasets overview, Campaigns overview, and a logout feature.

![Navigation area screen capture](https://github.com/Project-OSmOSE/osmose-app/assets/150901577/756ab836-c5d1-447e-8853-3881a05626d2)

### Campaigns overview

Annotation campaigns page is an overview of all available campaigns for the user currently logged in.<br />
For each campaign, there is a link to the Task list at the end of the line.

![Annotation campaigns screen capture](https://github.com/Project-OSmOSE/osmose-app/assets/150901577/e2dda648-5d72-499f-95b3-f00ef21a5559)

### Task list

The Annotation Tasks page lists the tasks for a given campaign, for the user currently logged in.

| Column   | Content                                                                   |
|----------|---------------------------------------------------------------------------|
| Filename | name of the task file                                                     |
| Dataset  | short name of the dataset                                                 |
| Date     | when this file was recorded                                               |
| Duration | duration of the task file                                                 |
| Status   | Created if the user hasn’t begun to annotate the file, Finished otherwise |
| Link     | a link to the Audio Annotator page for this task                          |

![Task list screen capture](https://github.com/Project-OSmOSE/osmose-app/assets/150901577/3b4b2cfd-0472-43f2-98f1-b9d4e52c4867)

## Audio annotator

### Overview

![Audio annotator overview](https://github.com/Project-OSmOSE/osmose-app/assets/150901577/7a120ebb-02fa-4e7d-a892-55de49944608)

This is the main page of the site: it allows to annotate a spectrogram visualization of a sound file.<br />
The spectrogram is labelled with time and frequency axes.

If this task has been annotated and submitted previously, the application will load and display previous annotations. Like new ones, these annotations can be modified or deleted.

The sound file is playable by clicking on the play / pause button under the spectrogram. A thin black playback bar is displayed over the spectrogram.

![Audio annotator play button, axes and playback bar screen capture](https://github.com/Project-OSmOSE/osmose-app/assets/150901577/c99cbead-3ade-4c5c-b4d4-47d2db8eb16a)

### Playback rate (only on Firefox)

The speed at which the sound file is played can be changed from a select list displayed (only on Firefox) next to the play button. Available speeds are 0.25x, 0.5x, 1x, 1.5x, 2x, 3x and 4x.<br />
There is no pitch correction so modifying the playback rate also modifies the frequency.

![Audio annotator with playback rate controls screen capture](https://github.com/Project-OSmOSE/osmose-app/assets/150901577/ab1b4851-c54c-4667-a798-7d70aacbad54)

### Control panel / zoom

The control panel allows to change the way the spectrogram is displayed.<br />
With the select list, the user can choose the way the spectrogram was generated among available settings.

A zooming feature is available by two means:

- Clicking / tapping the buttons on the control panel: the spectrogram is centered on the progress bar
- Scrolling over the spectrogram with a mouse or a touch pad: the spectrogram is center on the cursor position

The spectrogram only zooms on time (no zoom on frequency). The zoom is discrete: each zoom level offers pre-computed spectrograms, meaning levels are decided by the creator of the dataset.

![Control panel screen capture](https://github.com/Project-OSmOSE/osmose-app/assets/150901577/62e325e1-d5a2-4621-b743-7aacec9d5953)

### Create, tag, select and delete an annotation

There is two types of annotations : presence tag and box tag.
The presence tag indicate a presence in the whole file, the box tag only in the selected time/frequency area.
For each box tag label there is a presence tag for the same label.

To create a presence tag you need to check the wanted label in the "Presence / Absence" block.

![Create a presence tag](https://github.com/Project-OSmOSE/osmose-app/assets/150901577/9880f424-f9aa-4d09-a1cb-bba5c65f7ecf)

To create a box annotation, click on the spectrogram and drag over the area containing the feature.<br />
On click / tap release, the annotation is created and selected: it appears in Selected annotation block and in the Annotations list, both below the spectrogram.

![Annotation states: during creation / created / tagged](https://github.com/Project-OSmOSE/osmose-app/assets/150901577/c14f48f2-c22e-4cc3-a3a3-72cc9c37239e)

By default, the last tag selected is used to label your new annotation. You can switch your box tag by click on the corresponding button in the "Tags list" block.
Note that only selected presence tag can be used to annotate box.

![Create a box tag](https://github.com/Project-OSmOSE/osmose-app/assets/150901577/1b8904db-817a-4a9e-9d4a-9dff826497a0)

### Define your confidence

![Confidence bloc](https://github.com/Project-OSmOSE/osmose-app/assets/150901577/54ac8b64-6325-453b-9ddf-c0a913b15d16)

If your campaign has confidence indicators, you can define the level of confidence you have in your annotation.


### Selected annotation

The selected annotation block gives precise details about the annotation: start and end time, min and max frequency.
An annotation must have one and only one tag.

![Selected annotation block](https://github.com/Project-OSmOSE/osmose-app/assets/150901577/25f16ed6-de8f-4fde-a4ee-82d6a32d2333)

It also lists available tags (from the dataset). To tag / untag the annotation, press the matching button.

The selected annotation can be chosen by clicking on its header on the spectrogram, or its line on the annotation list.<br />
The header also allow playing the sound file only for the duration of the annotation, and deleting the annotation by pressing corresponding buttons.

### Comments

You can also edit a comment for each annotation, or for the task.

![Comment an annotation](https://github.com/Project-OSmOSE/osmose-app/assets/150901577/5f684d76-1e77-4a2b-b0c9-44261588da59)


### Annotation list

All the annotations created by the user for the current task are listed in the annotations list block, sorted by start time.

Table content:

- Start / end time for boxes
- Min / max frequency for boxes
- Tag, “-” if no tag has been selected yet
- Confidence level, if the campaign allows it
- An indicator of comment on the annotation

Clicking on an annotation selects it (it appears it the selected annotation block and can be tagged).

![Annotations list block screen capture](https://github.com/Project-OSmOSE/osmose-app/assets/150901577/4b22947c-675f-4fce-bfe0-32a93e93108a)

### Submit / navigation

The Submit & load next recording button works this way:

- If several annotations are not tagged, it displays an error message and stay on this task
- If all annotations are tagged (or if no annotation has been created), it saves them for this task, and loads the next available task
- If there is no next available task, the user is sent back to the task list for this campaign.

![Submit button screen capture](https://github.com/Project-OSmOSE/osmose-app/assets/150901577/3cbee2be-671b-44d0-82e4-78e6986e8bc8)

![Error message for untagged annotations screen capture](https://github.com/Project-OSmOSE/osmose-app/assets/150901577/ac4f13ee-7a5b-4ad3-8804-95e37469e8dd)
