# picoruby-stackchan-led

PicoRuby driver for the StackChan AI 12-pixel WS2812 LED ring with 4-mode animation support.

Controls 12 WS2812 RGB pixels arranged in a ring via the PY32 IO Expander's LED RAM interface. Supports independent per-side (left / right / both) animation: solid, off, blink, and breathing.

## Dependency

This gem requires `picoruby-py32-io-expander` at device build time. Both gems must be registered in your `build_config`:

```ruby
conf.gem github: 'bash0C7/picoruby-stackchan-led'
conf.gem github: 'bash0C7/picoruby-py32-io-expander'  # dependency
```

## Public API

### `StackchanLed`

```ruby
led = StackchanLed.new(py32)          # py32: PY32IOExpander instance
```

Initializes GPIO 13 (WS2812 data line) as push-pull output, sets pixel count to 12, and writes a blank (all-zero) frame on construction.

Constants:
- `StackchanLed::PIXEL_COUNT  # => 12`
- `StackchanLed::LED_DATA_PIN # => 13`
- `StackchanLed::LEFT_RANGE   # => (0..5)  — left half indices`
- `StackchanLed::RIGHT_RANGE  # => (6..11) — right half indices`

Pixel control:
```ruby
led.fill(r, g, b)                          # set all 12 pixels
led.set_rgb(i, r, g, b)                    # set pixel at index i
led.fill_range(start_idx, end_idx, r, g, b) # set a range of pixels
led.fill_left(r, g, b)                     # fill LEFT_RANGE (0..5)
led.fill_right(r, g, b)                    # fill RIGHT_RANGE (6..11)
led.clear                                  # set all pixels to (0,0,0)
led.show                                   # flush buffer to PY32 LED RAM
```

Brightness (0..100, default 100, clamped):
```ruby
led.brightness = 50                        # 50% brightness scaling
```

Animation (4 modes: `:solid`, `:off`, `:blink`, `:breathing`):
```ruby
led.animate_side(:both,  255,   0,   0, :blink)     # both sides, red, blink
led.animate_side(:left,    0, 255,   0, :breathing)  # left side, green, breathing
led.animate_side(:right,   0,   0, 255, :solid)      # right side, blue, solid
led.tick(now_ms)    # call each loop iteration with current timestamp (ms)
```

`side` values: `:both`, `:left`, `:right`.

### `StackchanLed::Animator`

Manages one half (left or right) of the pixel ring. Instantiated internally by `StackchanLed` — typically not used directly.

```ruby
animator = StackchanLed::Animator.new(led, pixel_range: (0..5))
animator.set(r, g, b, mode)   # activate mode immediately
animator.tick(now_ms)          # advance animation state
```

Constants:
- `BLINK_HALF_PERIOD_MS = 500`   — each blink half-cycle duration
- `BREATHING_STEP_MS    = 250`   — time per LUT step
- `BREATHING_LUT        = [0, 5, 20, 45, 70, 90, 100, 90, 70, 45, 20, 5]`

## Usage Example

```ruby
require 'stackchan-led'  # auto-requires py32-io-expander

i2c  = I2C.new(unit: :ESP32_I2C0, sda_pin: 12, scl_pin: 11, frequency: 400_000)
py32 = PY32IOExpander.new(i2c)

# Enable the PY32 VM_EN rail (GPIO 0) that powers the WS2812 LEDs, then settle.
py32.set_direction(0, true)
py32.digital_write(0, true)
sleep_ms 200

led  = StackchanLed.new(py32)

# Solid green on both sides
led.animate_side(:both, 0, 200, 0, :solid)

# Main loop
loop do
  now_ms = Machine.uptime_us / 1000
  led.tick(now_ms)
  sleep_ms 50
end
```

## Installation

Add to your `build_config/xtensa-esp-picoruby.rb`:

```ruby
conf.gem github: 'bash0C7/picoruby-stackchan-led'
conf.gem github: 'bash0C7/picoruby-py32-io-expander'  # dependency
```

Then run `rake r2p2:setup` to regenerate `picogem_init.c`.

## Host Tests (CRuby)

```bash
bundle install
bundle exec rake test
```

## License

MIT
