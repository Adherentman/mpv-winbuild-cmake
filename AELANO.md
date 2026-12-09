# Aelano libmpv for Windows

Fork of shinchiro/mpv-winbuild-cmake that produces the `mpv-dev-x86_64-*.7z`
consumed by `media_kit_libs_windows_video`. Differences from upstream:

- mpv pinned to v0.42.0 with `packages/aelano-mpv-retain-covering-frame.patch`
  (mpv-player/mpv#18650): an exact forward seek between two sparse video
  frames no longer clips the audio to the next frame.
- `packages/aelano-mpv-tls-verify-default.patch` keeps `tls-verify` off by
  default, as in mpv 0.36. mpv 0.42 turns it on, but the FFmpeg mbedtls build
  has no CA chain on Windows, so every HTTPS stream would fail.
- LGPL build, following media-kit/libmpv-win32-video-build: mpv
  `-Dgpl=false`, FFmpeg `--disable-gpl --enable-version3` with media-kit's
  codec, demuxer and protocol set. FFmpeg pinned to `ebbe65a1fe`.
- `.github/workflows/aelano.yml` builds x86_64 only. Run it manually; pass
  `release_tag` to publish a release.
