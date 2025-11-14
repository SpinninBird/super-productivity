Add idea: customizable task done sound[ideas-custom-task-done-sound.md](https://github.com/user-attachments/files/23547395/ideas-custom-task-done-sound.md)
# Customizable "task marked done" sound

**Idea author:** SpinninBird (via GitHub Discussion #5471)

## Motivation
Allow users to replace the default "task done" sound with a custom audio file (upload or link). Example use case: play the "GTA mission complete" jingle or any short audio for motivation.

## Proposed features
- UI in Settings → Notifications: "Custom 'task done' sound"
  - Option: None / Default / Upload local file / Use URL
  - Preview button to play the chosen sound
  - Volume / mute toggle for the event sound
- Constraints:
  - Accepted formats: mp3, wav, ogg
  - Max file size: e.g., 5 MB
- Security & privacy:
  - Uploaded files stored locally (not uploaded to remote servers)
  - If URL is used, show a CORS / remote-host warning

## UX suggestions
- Keep default unchanged. New option is opt-in.
- Offer a short sample gallery (3 examples) built-in.

## Implementation notes (high level)
- Add a small settings UI section (Settings → Sounds).
- Persist user selection in existing settings store (local).
- When task-complete event triggers, play selected sound if enabled.

## Additional notes
Happy to help refine wording / screenshots for the settings UI.
