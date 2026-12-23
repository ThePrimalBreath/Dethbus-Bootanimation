# Changelog

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versions are `MAJOR.MINOR`.

## [Unreleased]

## [1.0] - 2026-12-23

First release.

### Added

- Vancouver Dethbus boot animation: logo hold, spin-up with sparks and distortion waves, zip out, accelerating flash back in, spin down to a seamless loop.
- Even 30 fps motion: the earlier 24 fps cut dropped every fifth frame, which made the spin judder. The dropped frames are filled back in, for 397 frames in a 13.2 second loop.
- Shorter start: the logo now holds still for about 0.7 seconds, half as long as before.
- Livelier ending: the badge spins slightly past upright, then eases back into place.
- Three downloads: `bootvideo.mp4`, `cfg.txt` with the settings for the Video to Bootanimation module, and a ready 720 x 1594 `bootanimation.zip` that repeats for a little over four minutes, stops when the phone has booted, and holds one frame in memory at a time.
- README preview animation and social preview image.
- Install instructions for the Video to Bootanimation module, with credit to rhythmcache.
