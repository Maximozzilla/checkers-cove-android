# NoPop Checkers Cove (Android)

Classic checkers by the sea, made for the whole family: out-jump the
computer at three difficulty levels, or pass and play with a friend on
the same phone. Works fully offline.

## The NoPop promise

> **No ads. No popups. Just play.**
> AD-FREE GAMES AND APPS

NoPop games are **free and ad-free** — no ad banners, no popups in the
middle of your game, no accounts, no lives, no energy timers, and no
network needed. They work fully **offline** and never interrupt play to
sell you something. Checkers Cove is part of the NoPop family of ad-free
games and apps; every NoPop title keeps this promise.

## Features

- **Vs Computer** with **Easy, Medium and Hard** difficulty, or
  **2 Players** pass-and-play on one device.
- **Classic rules**: diagonal moves, captures by jumping, multi-jumps
  with the same piece, and kings that move and capture both ways once
  they reach the far shore.
- **Must-capture toggle**: play the classic way where an available jump
  must be taken, or switch it off for relaxed, optional captures.
- **Hint button** that suggests a strong move, plus **Undo** and
  **Restart** whenever you want them.
- **Win/loss record** against the computer, saved on-device along with
  your mode, difficulty and sound settings.
- **Look & feel**: a sandy cove board with Coral and Deep pieces,
  glowing move highlights, a small dimmed corner HUD (pieces left,
  captures, whose turn), and no popups in the middle of the screen
  during play. The pause screen only appears when you tap pause; the
  results screen appears only after a game ends.
- **Touch-first**: tap a piece, tap a glowing square. Haptic feedback
  and synthesized sounds with a mute toggle. No zoom, no scrolling, no
  network.

## How to play

1. You are **Coral** and move first. Tap one of your pieces, then tap a
   glowing square to move diagonally.
2. Jump over a neighbouring rival piece into the empty square beyond
   to capture it. If another jump is waiting, the same piece keeps
   going!
3. Reach the far shore to become a **King** — kings move and capture
   both forwards and backwards.
4. Win by capturing every rival piece, or by leaving your rival with
   no legal move. If nobody captures or crowns a king for 40 moves
   each, the game is a draw.

## Build

Requires JDK 17 and Android SDK build-tools 34 + platform 34:

```bash
export JAVA_HOME=/path/to/jdk-17
export ANDROID_SDK_ROOT=/path/to/android-sdk
./build-apk.sh
```

This produces `build/CheckersCove-v1.0.apk`.

## Install

[⬇ Download CheckersCove-v1.0.apk](https://github.com/minhasar/checkers-cove-android/releases/download/v1.0/CheckersCove-v1.0.apk)
on your phone and open it. Android may ask you to allow installs from your
browser once. New games and apps are added daily at
[minhasar.github.io/nopop](https://minhasar.github.io/nopop/).

NoPop by Maximozzilla.
