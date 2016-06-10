|  **Namespace** | **Old signal name** | **Parameters** | **New signal name** | **Description** |
|  ------ | ------ | ------ | ------ | :------: |
|  core | galicaster-init |  | init | Galicaster initialization |
|  test | pr |  | pr |  |
|  rec | upcoming-recording |  | recorder-upcoming-event | There is an upcoming recording (in the next 30 minutes or less) |
|   | start-record |  | recorder-started | A recording has started |
|   | starting-record |  | recorder-starting | A recording is going to start |
|   | stop-record |  | - |  |
|   | restart-preview |  | - |  |
|   | update-rec-vumeter |  | recorder-vumeter | Send new vu meter value (recorder) |
|   | recorder-error |  | recorder-error | There was an error in the recorder |
|   | reload-profile |  | action-reload-profile | Action in order to reload the recorder using the current profile |
|   | start-preview |  | - |  |
|   | recording-closed |  | recorder-stopped | A recording has stopped |
|  audio | audio-mute |  | audio-mute | The audio is muted |
|   | audio-recovered |  | audio-recovered | The audio is recovered |
|   | enable-no-audio |  | action-enable-audio-msg | Enable the message "No audio" |
|   | disable-no-audio |  | action-disable-audio-msg | Disable the message "No audio" |
|  player | update-play-vumeter |  | player-vumeter | Send new vu meter value (player) |
|   | play-stopped |  | player-stopped | Player stopped |
|   | play-list |  | action-play-mp | Action in order to playback files in a mediapackage |
|  mediamanager | refresh-row |  | action-mm-refresh-row | Action in order to refresh any row in the Media Manager |
|  status | update-play-status |  | - |  |
|   | update-rec-status |  | recorder-status | Update of the recorder status |
|   | update-video |  | - |  |
|   | start-before |  | - |  |
|  distribution | change-mode |  | action-view-change | Action in order to change the current view of Galicaster |
|   | galicaster-status |  | view-changed | The view has changed |
|   | galicaster-quit |  | action-quit | Action in order to ask for quitting Galicaster |
|   | galicaster-notify-quit |  | quit | Quit galicaster |
|   | galicaster-shutdown |  | action-shutdown | Action in order to ask for shutting down Galicaster |
|   | galicaster-notify-shutdown |  | shutdown | Shutdown |
|  timer | galicaster-notify-nightly |  | timer-nightly | Nightly timer |
|   | galicaster-notify-timer-short |  | timer-short | Short timer |
|   | galicaster-notify-timer-long |  | timer-long | Long timer |
|   | after-process-ical |  | ical-processed | An ical file was processed |
|  net | net-up |  | opencast-status (True) | The opencast connection is alive |
|   | net-down |  | opencast-status (False) | Opencast is unreachable |
|  about | show-about |  | - |  |
|  provisional | create-mock-mp |  | action-create-mock-mp | (Unused) |
|  worker | start-operation |  | operation-started | An operation has started |
|   | stop-operation |  | operation-stopped | An operation has stopped |