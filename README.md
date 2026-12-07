# kanariv-ffmpeg

Trimmed, decode-only **LGPL-2.1** FFmpeg prebuilt binaries and build recipes for [kanariv](https://github.com/AhmedowM/kanariv).

## License

Built without `--enable-gpl`, `--enable-nonfree`, or `--enable-version3` (see [`cmake/ffmpeg_trimmed_flags.txt`](cmake/ffmpeg_trimmed_flags.txt)).
Every GitHub Release includes:
- Prebuilt archives (`ffmpeg-trimmed-<version>-<target>.tar.gz`)
- Exact corresponding upstream FFmpeg source tarball (`ffmpeg-<version>.tar.xz`)
- `LICENSE` (GNU Lesser General Public License v2.1)

## Targets

- **Desktop:** `windows-x86_64`, `windows-arm64` (experimental), `linux-x86_64`, `linux-arm64`, `macos-arm64`, `macos-x86_64` (experimental)
- **Android (API 24, NDK r30):** `android-arm64-v8a`, `android-armeabi-v7a`, `android-x86_64`, `android-x86`
- **WebAssembly (Emscripten, static `.a`):** `wasm`
