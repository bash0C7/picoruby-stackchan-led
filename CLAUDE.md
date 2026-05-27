# picoruby-stackchan-led

Standalone PicoRuby mrbgem — StackChan AI 12-pixel WS2812 LED driver with 4-mode per-side animation.

## Gem overview

- 12 WS2812 RGB pixels arranged in a ring, split left (0..5) and right (6..11)
- GPIO 13 of the PY32 IO Expander is the WS2812 data line
- LED RAM writes go through `picoruby-py32-io-expander` (cross-gem dependency at device build time)
- 4 animation modes per side: `:solid`, `:off`, `:blink`, `:breathing`
- `StackchanLed::Animator` handles per-side state; instantiated lazily by `StackchanLed`

## On-device require name

```ruby
require 'stackchan-led'          # hyphenated — NOT stackchan_led
require 'py32-io-expander'       # sibling gem, loaded separately
```

## PicoRuby compatibility

- Do NOT use: `defined?`, `Hash#fetch`, `String#reverse`, `String#rjust`, inline `rescue`, `proc`, `lambda`
- Do NOT use keyword argument shorthand (`key:` bare) in method calls — always `key: value` explicit
- Keep method definitions simple; avoid patterns not validated against PicoRuby source
- When uncertain, check `chiebukuro_query_ruby_knowledge` or inspect the PicoRuby source tree (https://github.com/picoruby/picoruby) directly

## Host test setup

- CRuby (MRI) via rbenv, `bundle exec rake test`
- `test/test_helper.rb` shims `py32-io-expander` via `$LOADED_FEATURES <<` (not a real gem here)
- `FakePY32` in `test_helper.rb` records all LED RAM / GPIO calls for assertion
- Do NOT add a py32-io-expander gem to `Gemfile` — the shim handles it for host tests

## mrblib structure

```
mrblib/
  stackchan_led.rb        # StackchanLed class — pixel buffer + show + animate_side + tick
  stackchan_led/
    animator.rb           # StackchanLed::Animator — per-side blink / breathing state machine
```

Both files are auto-bundled by the gem build; no intra-gem `require` calls between them on device.

## Cross-gem dependency

`picoruby-py32-io-expander` must appear in `build_config` alongside this gem. The `require 'py32-io-expander'` line in `mrblib/stackchan_led.rb` is correct and must remain — it is a device-time cross-gem require, not removable.

## Commit / dev discipline

- English commit messages, Conventional Commits style
- No Python, no silent exception swallowing
- Never disable tests to fake green
- Do NOT modify mrblib production code to pass tests — if a test reveals a real bug, surface it as a concern
