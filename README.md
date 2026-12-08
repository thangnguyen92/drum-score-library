# Drum Score Library (published build)

Static build of the score library player: drum notation that follows the audio,
with synced lyrics where a song has them.

Live at **https://thangnguyen92.github.io/drum-score-library/**

Generated from the local project (`web-player/`) with `node tools/publish.mjs`.
Do not edit these files by hand — rebuild and re-publish instead.

Songs marked `localOnly` in the project manifest are withheld by the publish
step and never appear here.

- `library.json` — song registry
- `songs/<slug>/` — MusicXML score, audio, optional LRC lyrics
