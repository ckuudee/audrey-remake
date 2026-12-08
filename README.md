# Audrey Remake

A small, browser-only spoken-digit recognizer that only knows the voices it was calibrated with.
Made for UW CSE 480 (Part 4: Creator) as a speculative artifact about how speech recognition
inherits a "standard speaker" default from the data it is tuned to.

**Live demo:** see the repository's GitHub Pages link.

## Background

In 1952 Bell Labs built Audrey, which recognized the spoken digits 0-9. Its high reported accuracy
was measured on voices it had been tuned to. This remake works the same way: it has no built-in
knowledge of speech and only compares what you say to recordings you calibrate it with.

## How to use

1. Pick or add a speaker, then record each digit 0-9 (Step 1, Calibrate).
2. Say the digit shown and see what Audrey hears (Step 2, Test).
3. Compare accuracy on calibrated voices against everyone else (Step 3, Scoreboard).
4. Calibrate a previously failing speaker and watch their old results change.

## How it works

Audio -> trim silence -> MFCC features (pre-emphasis, 25 ms frames, FFT, 26 mel filters, DCT) ->
per-clip mean removal -> dynamic time warping against stored samples -> nearest digit.
Plain JavaScript, no dependencies, no server.

## Privacy

Audio is never uploaded or saved. Only numeric features (not playable sound) are kept in your
browser's local storage until you press "Clear everything".

## Limitations

- A toy template matcher, not modern ASR. It shows the mechanism, not the size of real-world
  disparities (see Koenecke et al., 2020, PNAS).
- Results depend on your mic, room noise, and consistency. Small sample sizes mean noisy numbers.
- It never labels anyone's race or gender.

## Run locally

    python -m http.server 8000

then open http://localhost:8000 (browsers require a secure context such as localhost for microphone access).

## AI assistance

Built with Claude Code assistance.
