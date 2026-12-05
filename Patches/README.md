# Vendored JUCE patches

The JUCE modules vendored under `JuceLibraryCode/modules` are based on JUCE
9.0.6 with four local patches, kept as the patch files in this folder.

Two of them are in `juce_midi_ci`, because stock JUCE (verified absent through
JUCE 9.0.6 as of December 2026) doesn't support what the MPE Profile
negotiation needs:

- **`juce_midi_ci-profile-inquiry-inactive.patch`**: a Profile Inquiry Reply
  must list a profile as either enabled or disabled, but stock
  `ChannelProfileStates::getInactive()` returns every supported profile,
  including the active ones, so active profiles were also reported as disabled.
  The fix excludes active profiles from the inactive list.
- **`juce_midi_ci-profile-details-inquiry.patch`**: stock JUCE unconditionally
  NAKs a Profile Details Inquiry with a non-zero target. This adds a
  `profileDetailsInquired()` hook to `ci::ProfileDelegate` (default: empty, which
  still NAKs) and makes the profile host answer with the delegate's data, so a
  responder can serve the MPE Profile optional-features inquiry.

The other two are in `juce_audio_devices`, and fix MIDI message loss on Linux
and a missing port on macOS:

- **`juce_alsa-midi-1-bytestream.patch`**: JUCE 9 registers every ALSA client as
  MIDI 2.0, which makes the sequencer carry UMP. Sending then combines the
  controllers of an RPN or NRPN into one MIDI 2.0 message, and receiving decodes
  that message to nothing, so RPN and NRPN traffic disappears between MIDI 1.0
  applications on Linux. The fix registers as a MIDI 1.0 client and always sends
  a bytestream.
- **`juce_coremidi-multi-group-endpoints-as-midi-1.patch`**: CoreMIDI describes
  some devices as MIDI 2.0 with a single endpoint that spans several groups and
  no endpoint for a group alone. The network session of macOS is one. JUCE
  takes such a device as a UMP device and lists a MIDI 1.0 port for each group
  that has an endpoint of its own, which here is none, so the network session
  never shows among the MIDI ports. The fix leaves such a device to JUCE's
  search for endpoints outside a UMP device, which lists its endpoints as
  MIDI 1.0 ports.

The same patches are applied in SendMIDI, ReceiveMIDI and RouteMIDI, keeping
their vendored modules identical.

## Re-applying

`Projucer --resave` re-copies the modules from the external JUCE and **silently
overwrites these patches**. After a resave, restore the vendored code before
committing:

```
git checkout -- JuceLibraryCode/modules JuceLibraryCode/AppConfig.h
```

To apply the patches onto a fresh stock module copy instead (for example after
deliberately updating the vendored JUCE), from the repository root:

```
git apply Patches/juce_midi_ci-profile-inquiry-inactive.patch
git apply Patches/juce_midi_ci-profile-details-inquiry.patch
git apply Patches/juce_alsa-midi-1-bytestream.patch
git apply Patches/juce_coremidi-multi-group-endpoints-as-midi-1.patch
```

Note that JUCE ships these sources with CRLF line endings while the vendored
copies are LF; if a fresh copy still has CRLF, apply with
`git apply --ignore-whitespace` (or normalize to LF first) and verify with
`git apply --reverse --check <patch>`, which succeeds when a tree contains
exactly what a patch describes.
