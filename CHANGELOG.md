# Changelog

## [Unreleased]
- Fixed documentation in `boards/atsamv71_xult` to refer to `probe-rs` instead of `cargo-embed`


### Added
- Added `build.rs` to check if memory.x changed

### Changed
- `pio::bank::BankInterruptsIter::next`: increase performance by extracting irq index via Rust built-ins.

### Fixed
- Fixed an elided lifetime warning in spi.rs

### Fixed
- Fix issues with USB that were affecting reliable operation.

## [v0.4.6] 2025-03-31

### Changed
- All the fixes for new PACs populated.
- Update `cortex-m` version in examples to `0.7.7`.
- MSRV bump to 1.74.0.

### Removed
- Remove support for sample variants (w/o letter 'B' in chip model) as SVDs for them are no longer supported by Microchip.

## v0.4.5 2025-03-19

### Added

- [Integration](https://crates.io/crates/mcan-core) with the [`mcan`](https://crates.io/crates/mcan) crate.
- Implementation of blocking::i2c::Transactional trait from [embedded-hal](https://crates.io/crates/embedded-hal) for TWI device.
- Support for `critical-section` feature, falling down to PAC optional dependency.
- Add `rust-analyzer.json` used by Neovim plugin `rustaceanvim` to `.gitignore`.

### Changed
- Remove `rust-toolchain.toml` and control MSRV from `.github/workflow/` files instead.
- Update `cortex-m-rt` version in examples to `0.7.3`.
- Switched from AFE0_AD6 to  AFE0_AD8 for the atsamv71_xult board ADC example code.
- The `rt` separated to not act as part of chip selection feature any more.
- Bump PACs to v0.33.5

### Removed
- Huge generated source code for PACs removed, new location for them [`atsamx7x-pac`](/atsams-rs/atsamx7x-pac) (user side generated)

### Fixed
- Examples now build and link again.
- Examples now build again again.
- [#62] Remove ambiguous reexports from `src/serial/mod.rs`.
- TWIHS: Fix issue with clock frequency calculation.
- Fix CI: source of PACs matrix + clippy satisfaction.
- Fixes doctest use of `take()` which now require `critical-section`.

## [v0.4.2] 2022-11-06

### Added

- CI: `-D warnings` flags to cargo workflows to catch documentation errors.
- cargo: enable features for [docs.rs](https://docs.rs/crate/atsamx7x-hal/0.4.2) builds

## [v0.4.1] 2022-10-26

### Changed

- The special-on-reset pins `PB4/5/6/7/12` are now completely unavailable, if the `reconfigurable-system-pins` feature is not enabled.
- `Usart<Usart1>` and `Twi<TwiHS1>` are now only available if the `reconfigurable-system-pins` feature is enabled, as they cannot obtain a valid pin configuration without it.

### Removed

### Fixed

- `Usart::enter_mode`: initial configuration of port as USART is now permitted.
- Enabled features for the `hal` docs build to fix issue publishing to `docs.rs`

## [v0.4.0] 2022-10-19

### Added

- GitHub CI.
- Templates for PACs restored, so we create both correct `Cargo.toml` and `README.md` required to publish to `crates.io`.

### Changed

- [Sealed](https://rust-lang.github.io/api-guidelines/future-proofing.html#sealed-traits-protect-against-downstream-implementations-c-sealed) all HAL-internal traits to disallow potentially unsound downstream trait implementations.
- Regenerated PACs with `svd2rust 0.25.1` using up-to-date (2022-05-18) SVDs. These SVDs are now vendored in this repository, instead of using a submodule.
- Cargo Workspace sorted, so local builds and crate publications work.
- Updates to `update-pacs.sh` script, moved to tools.

### Removed

- Unused auxiliary script `hal/build.sh`.
- Deprecated `.ci/` configuration files and Gitlab CI.

### Fixed
- HAL build when targeting `sams70n19b`.

## [v0.3.0] 2022-08-26

### Added
- `tc` module: abstrations of Timer Counter channels:
  - `tc::Generate` channels: [`Monotonic`](https://docs.rs/rtic-monotonic/1.0.0/rtic_monotonic/trait.Monotonic.html), [`ehal::timer::{Countdown,Cancel}`](https://docs.rs/embedded-hal/0.2.7/embedded_hal/timer/index.html), and [`ehal::blocking::delay::Delay{Ms,Us}`](https://docs.rs/embedded-hal/0.2.7/embedded_hal/blocking/delay/index.html) implementations.
  - `tc::Capture` channels: measurement of frequencies, read from `TIOAx` `tc::ChannelInputPin<_, _ , A>`s, with subsampling support.
- `boards/atsamv71_xult/examples`:
  - `blinky_tc`: blinks a LED by use of a `tc::Monotonic`; and
  - `blinky_tc_irq`: blinks a LED by use of a `tc::Timer`.
- `serial::Uart::UartError::PrescalerUnderflow` error.
- `serial::Uart::UartError::InvalidPck` error.
- `pwm` module: allows frequencies and duty-rates to be independently set for each `pwm::Channel`, with help from `ehal::PwmPin`.
- `hal/rust-toolchain.toml` that pins `rustc` (and relevant components/targets) to MSRV 1.63.0.
- Crate feature: `reconfigurable-system-pins`; see below.
- CI job that enforces `CHANGELOG.md` additions, unless the MR is labelled `skip-changelog`.

### Removed
- `serial::Uart::UartError::BaudRateNotInRange` error.
- `serial::Uart::reconfigure`, which did not exhaustively error check input parameters.

### Fixed
- `Pck::configure` now records its output frequency correctly.
- `Uart::{new,reconfigure}`: now rounds the calculated prescaler to the closest value instead of rounding down.
- `Uart::new`: now returns `Err(UartError::InvalidPck)` if the baud-rate generating `Pck` is not at least three times slow than the peripheral clock (`HostClock`).
- Clippy warnings in `boards/*/examples/*`.
- The special-on-reset pins `PB4/5/6/7/12` are now switched from their alternate modes (ERASE, TCK/SWCLK, TMS/SWDIO, TDO/TRACESWO, TDI, respectively) to a regular PIO pin upon a `Pin::into_{mode,peripheral,input,output}`, if the `reconfigurable-system-pins` feature is enabled.

### Changed
- `Pck::configure` now takes a `u16` prescaler instead of a `u8`, and returns `Err(PckError)` if the prescaler cannot be applied.
- Renamed `serial::ExtU32` to `serial::ExtBpsU32`, in order to not clash with `fugit::ExtU32`.

## [v0.2.1] 2022-08-08

### Fixed
- `boards/`: Incorrect HAL crate version.

## [v0.2.0] 2022-08-08

### Added
- Nonexhaustive APIs for the following peripherals:
  - PMC;
  - EFC (to configure flash wait states only);
  - GPIO;
  - Serial peripherals: SPI, TWI (I²C), UART and USART (SPI/UART only);
  - AFEC (ADC);
  - RTT (for RTIC scheduling, `ehal::blocking::delay::Delay*` impl); and
  - USB support (via `usb-device`).
- SAM V71/E70 Xplained Ultra/Pro board examples for most above peripherals.
- GitLab CI configuration.

## [v0.1.0] 2022-03-16

* [cmsis-svd](./cmsis-svd/README.md) submodule as source of SVD files instead of collection in LFS (#2)
* [svd2rust] v0.21.0 used for PAC generation (#2)
* watchdog disabling facility (#4)

## [v0.0.2] 2020-06-03

* same70*: added foundations for ATSAME70 series support
* Commitment to 0BSD license following practice from other PAC/HAL crates

## [v0.0.1] 2019-07-31

* pac: Generated for ATSAMS70 family
* hal: Just very simple stuff added
* automation script in Python

[Unreleased]: https://github.com/atsams-rs/atsamx7x-rust/compare/v0.4.6...HEAD
[v0.4.6]: https://github.com/atsams-rs/atsamx7x-rust/compare/v0.4.2...v0.4.6
[v0.4.2]: https://github.com/atsams-rs/atsamx7x-rust/compare/v0.4.1...v0.4.2
[v0.4.1]: https://github.com/atsams-rs/atsamx7x-rust/compare/v0.4.0...v0.4.1
[v0.4.0]: https://github.com/atsams-rs/atsamx7x-rust/compare/v0.3.0...v0.4.0
[v0.3.0]: https://github.com/atsams-rs/atsamx7x-rust/compare/v0.2.1...v0.3.0
[v0.2.1]: https://github.com/atsams-rs/atsamx7x-rust/compare/v0.2.0...v0.2.1
[v0.2.0]: https://github.com/atsams-rs/atsamx7x-rust/compare/v0.1.0...v0.2.0
[v0.1.0]: https://github.com/atsams-rs/atsamx7x-rust/compare/compare/v0.2.0...v0.1.0
[v0.0.2]: https://github.com/atsams-rs/atsamx7x-rust/compare/v0.0.1...v0.0.2
[v0.0.1]: https://github.com/atsams-rs/atsamx7x-rust/compare/tree/v0.0.1
[svd2rust]: https://github.com/rust-embedded/svd2rust
