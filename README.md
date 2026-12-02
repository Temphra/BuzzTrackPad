# BuzzTrackPad

Use your Mac's trackpad as a notification buzzer: a ding-dong, a phone-style vibration, or any macOS alert
sound, played through the trackpad's haptic motor. You feel it under your hand, and you hear it on the desk
even with the Mac muted.

> **Based on [os6/nospeaker](https://github.com/os6/nospeaker) by Cody Collier** (MIT), which found how to
> make the trackpad's motor talk. BuzzTrackPad is an independent fork and is not affiliated with or endorsed
> by the original author. The original README is kept at [docs/nospeaker-README.md](docs/nospeaker-README.md).

BuzzTrackPad is developed by Temphra Inc.

## Status

Early. Today it is the `nospeaker` command-line program plus three options added here:

```sh
./build.sh                                            # builds ./nospeaker
./nospeaker --chime                                   # ding-dong
./nospeaker --buzz                                    # phone vibrate pattern
./nospeaker --file /System/Library/Sounds/Glass.aiff  # an alert sound's tones
./nospeaker --external --chime                        # through a Magic Trackpad instead
```

Also included: `--transpose` from upstream PR #16 by Gavin Wang.

Planned: a menu bar app with a signed DMG, sound choices, and a one-click hook for Claude Code notifications.

## Requirements

A Mac with a Force Touch trackpad (MacBook 2015 or later, or Magic Trackpad 2 or later), macOS 12 or later.
It drives the motor through MultitouchSupport, a private macOS framework, so a macOS update can break it.

## License

MIT. See [LICENSE](LICENSE): the original copyright notice is kept, as the license requires.
