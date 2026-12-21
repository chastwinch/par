# Tooth Quest

Home Assistant config for Xeno's toothbrushing pocket-money system.

## Setup

1. Merge `helpers.yaml` into your `configuration.yaml` (or recreate the
   three helper types via **Settings > Devices & Services > Helpers**).
2. Merge `automations.yaml`'s `automation:` entries into your existing
   automations (or paste each one into
   **Settings > Automations & Scenes > Create Automation > Edit in YAML**).
3. Replace the placeholders before reloading:
   - `binary_sensor.xenos_toothbrush` — your contact sensor entity
   - `media_player.bathroom` — your bathroom media player entity
   - `notify.mobile_app_parent_phone` — your mobile_app notify service
   - the three `media-source://media_source/local/tooth_quest/*.mp3` paths
     — point these at MP3s you've placed under `/config/media`
4. Reload YAML config (Developer Tools > YAML, or restart) — no full
   restart required for helpers/automations.

## How it works

Four automations: brushing logic, notification actions, daily AM/PM reset,
and monthly payout reset.

- **Auto-approve (>= 120s open)**: marks AM/PM brushed, adds £0.75
  (capped at £45/month), plays a success sound. A later brush in a
  period that is already marked brushed is ignored. If a pending
  review exists for the same period, it is cleared so Approve cannot
  credit that period twice.
- **Pending review (10-119s open)**: sends an actionable notification
  to the parent with Approve/Deny buttons; the AM/PM slot is recorded
  in `input_text.xeno_pending_period` so approving later (even outside
  the AM/PM window) still credits the right one. Approve/Deny only
  apply while a review is pending.
- **Ignored (< 10s open)**: filters out accidental knocks.
- **Daily reset**: at 00:00, turns off `xeno_brushed_am` and
  `xeno_brushed_pm` and clears `xeno_pending_period`. The pending
  review flag stays on so an unreviewed evening brush can still be
  approved the next morning without marking today's slot.
- **Monthly reset**: on the last calendar day of the month at 23:59,
  notifies the parent of the final balance and resets everything to 0.
