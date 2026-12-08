# Spider Dinner

A tap-to-smash arcade game for Android. *They say we eat up to half a kilogram of spiders in our sleep. Now you can prevent it.*

Spiders crawl around the screen while you sleep with your mouth open. Tap them before they wander in. Every spider that reaches your mouth costs a life.

## Gameplay

- **Tap a spider** to smash it and score a point. A short pause between taps (300 ms) stops you from spamming the screen.
- **Spiders enter from the edges** at random positions and random speeds, and bounce off the sides of the screen. When one touches the mouth, it snaps shut and you lose a life.
- **One eaten spider = one life lost.** Every 50 points earns an extra life.
- **Levels:** the first wave has 4 spiders. When a wave is cleared, the next level starts with one more.
- **Game over screen** with your score, the best score, a spinning-wheel animation, and a banner ad (Google Mobile Ads).
- A smash sound effect.

## Project

Plain Android with a custom game loop, no game engine:

```text
src/source/app/smashspider/
├── MainActivity.java       Main menu
├── PlayGameActivity.java   Hosts the game view
├── GameOverActivity.java   Score, best score, banner ad
└── game/
    ├── CanvasView.java     SurfaceView: drawing, touch handling, levels, lives
    ├── GameLoopThread.java The render and update loop
    ├── Spider.java         Spider sprite, spawn position, movement, hit test
    ├── Mouth.java          Open and closed mouth
    ├── GameScore.java, GameLife.java, NewLevel.java, Background.java, TempSprite.java
res/                        Layouts for each screen density, drawables, sounds
PrekladySpiderDinner        Store description in English and Slovak
```

The package name is `source.app.smashspider` (the game started as *Smash Spider*). Minimum Android version: 2.3 (API 9).

## Building it

This is an Eclipse ADT project from 2015. It references two library projects by relative paths outside the repository (`appcompat_v7` and the old `google-play-services_lib`), so it will not build as is.

To build it in Android Studio:

1. Choose **File → New → Import Project** and select this folder so Android Studio converts it to Gradle.
2. Replace the two library references with Gradle dependencies, for example `androidx.appcompat:appcompat` and `com.google.android.gms:play-services-ads`, and update the imports.
3. Put your own AdMob ad unit ID in `GameOverActivity.java`, or remove the ad.
4. Raise `minSdk`, `compileSdk`, and `targetSdk` to versions you have installed.

`SpiderDinner.apk` and `bin/` contain old builds.
