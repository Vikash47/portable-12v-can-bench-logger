# portable-12v-can-bench-logger

Quick bench setup for logging CAN frames, checking wake/sleep timing, and catching
dropped cyclic messages without tying up a full HIL rig.

## Setup

USB-to-CAN adapter, regulated 12V supply (or OBD-II breakout), and the Python script
in this repo to flag missed frame intervals and write a CSV.

## Bench checklist

1. Set the 12V supply current limit (around 2A) and check bus termination (~60 ohm across CAN-H/CAN-L with both ends terminated).
2. Open the USB-CAN adapter at the right bitrate (usually 500 kbps) and confirm zero error frames.
3. Switch T15 ON, start logging, and make sure expected cyclic IDs show up at normal period.
4. Stop a simulated peer message or flip an input and verify the timeout gap gets flagged with a timestamp.
5. Switch T15 OFF and watch the bus drop to sleep within the fallback timer.
6. Save the CSV output with the ticket or test note.

## Run

`python3 can_timeout_watch.py`

## Notes

- Fuse the 12V feed when tapping a vehicle OBD-II or accessory line.
- Do not transmit unverified frames on a live vehicle bus.
