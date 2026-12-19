<div align="center">

# Vizcore

<p align="center">
  <a href="https://rubygems.org/gems/vizcore"><img src="https://img.shields.io/gem/v/vizcore?style=flat-square&amp;label=gem&amp;color=319e8c&amp;logo=rubygems&amp;logoColor=white" alt="RubyGems version"></a>
  <a href="https://rubygems.org/gems/vizcore"><img src="https://img.shields.io/gem/dt/vizcore?style=flat-square&amp;label=downloads&amp;color=4d69af" alt="Total RubyGems downloads"></a>
  <a href="vizcore.gemspec"><img src="https://img.shields.io/badge/Ruby-3.2%2B-cc342d?style=flat-square&amp;logo=ruby&amp;logoColor=white" alt="Ruby &gt;= 3.2.0"></a>
  <a href="https://github.com/ydah/vizcore/actions/workflows/main.yml"><img src="https://img.shields.io/github/actions/workflow/status/ydah/vizcore/main.yml?style=flat-square&amp;branch=main&amp;label=CI" alt="CI status"></a>
  <a href="LICENSE.txt"><img src="https://img.shields.io/badge/license-MIT-356aa0?style=flat-square" alt="MIT license"></a>
</p>

<p align="center">
  <a href="https://github.com/ydah/vizcore/actions/workflows/codeql.yml"><img src="https://img.shields.io/github/actions/workflow/status/ydah/vizcore/codeql.yml?style=flat-square&amp;branch=main&amp;label=CodeQL" alt="CodeQL status"></a>
  <a href="https://ydah.github.io/vizcore/"><img src="https://img.shields.io/badge/documentation-reference-317a66?style=flat-square" alt="Documentation"></a>
  <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/changelog-history-626b80?style=flat-square" alt="Changelog"></a>
  <a href="https://github.com/ydah/vizcore/issues"><img src="https://img.shields.io/github/issues/ydah/vizcore?style=flat-square&amp;label=issues" alt="Open issues"></a>
</p>

<p align="center">
  <a href="#install">Install</a> · <a href="#quick-start">Quick Start</a> · <a href="#documentation">Documentation</a> · <a href="#development">Development</a> · <a href="#license">License</a>
</p>

</div>

Vizcore is a Ruby gem for audio-reactive VJ visuals. Define scenes in Ruby, stream them to a browser renderer, and map audio analysis, beats, MIDI, OSC, and live controls to visual parameters.

<p align="center">
  <img src="docs/assets/vizcore-demo.gif" width="640" alt="Animated Vizcore demo where detected beats expand concentric rings" />
</p>

## Install

Requirements:

- Ruby `>= 3.2`
- PortAudio for microphone input
- ffmpeg for MP3/FLAC input and MP4 output
- fftw3 optional for faster FFT analysis

```bash
# macOS
brew install portaudio ffmpeg
brew install fftw # optional

# Ubuntu / Debian
sudo apt install -y libportaudio2 libportaudio-dev ffmpeg
sudo apt install -y libfftw3-dev # optional
```

```bash
gem install vizcore
# or
bundle add vizcore
```

## Quick Start

```bash
vizcore doctor
vizcore demo
```

Open `http://127.0.0.1:4567`.

To run a scene file directly:

```bash
vizcore start examples/basic.rb
vizcore start examples/neon_grid_mesh.rb --audio-source file --audio-file examples/assets/complex_demo_loop.wav
```

## Minimal Scene

Scenes are plain Ruby files:

```ruby
Vizcore.define do
  scene :readme_demo do
    layer :beat_rings do
      palette "#24f6ff", "#ff2bbd", "#caff2e"

      circle count: 4 do
        radius 92
        stroke 3
        map beat_pulse,
            to: :radius,
            gain: 160.0,
            min: 56,
            max: 164,
            attack: 1.0,
            release: 0.2
      end
    end
  end
end
```

Run it with:

```bash
vizcore start scene.rb
```

## Useful Commands

```bash
vizcore start SCENE_FILE
vizcore start --manifest vizcore.yml
vizcore gallery
vizcore validate SCENE_FILE
vizcore devices audio
vizcore devices midi
vizcore snapshot SCENE_FILE --out screenshot.png
```

Use `vizcore help` for the full CLI.

Browser routes:

- `/` visual output with operator controls
- `/projector` clean projection output
- `/control` separate operator panel

## Documentation

- Project site: <https://ydah.github.io/vizcore/>
- Examples: [examples/README.md](examples/README.md)
- Changelog: [CHANGELOG.md](CHANGELOG.md)
- Runtime layer reference: `vizcore layers`
- Ruby DSL reference: `vizcore dsl-docs`
- Shader uniform reference: `vizcore shader-docs`

## Development

```bash
bundle install
npm install --prefix frontend
bundle exec rspec
npm --prefix frontend test
bundle exec rake release:verify
```

## License

MIT
