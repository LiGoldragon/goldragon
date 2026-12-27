# Microphone volume setters

Each account's file is a single `MicrophoneVolumeSetters` Datom, the list of
Pulse client binaries that may set the source's gain. The empty list names no
setters. The transfer package reads the selected file directly while generating
its session-local Pulse override. The file moves unchanged to that user's
Horizon field when an appropriate Horizon and Lojix can project it.

This is a Pulse compatibility rule, not trusted executable identity, nor a
control on native PipeWire or ALSA. The cluster definition, flake outputs and
deployment format are unchanged.
