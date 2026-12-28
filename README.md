# Baz

[![CI](https://github.com/neilslater/ruby_nex_cpp/actions/workflows/ci.yml/badge.svg)](https://github.com/neilslater/ruby_nex_cpp/actions/workflows/ci.yml)

Example of gem that combines Ruby and C++ native extension.

## Installation

Add this line to your application's Gemfile:

    gem 'baz'

And then execute:

    $ bundle

Or install it yourself as:

    $ gem install baz

## Usage

This gem is a do-nothing skeleton, built starting from

    $ bundle gem baz

and then continued by adding support for native extensions in C++.

Its purpose is to be a reference or starting point for other gems with both Ruby and C++ code.

## Supported Ruby versions

Baz supports Ruby 3.3 and newer. CI builds the extension and runs the specs on
Ruby 3.3, 3.4, 4.0, and 4.1 on Linux and Windows. See Ruby's
[maintenance schedule](https://www.ruby-lang.org/en/downloads/branches/) for
the current status of each release series.

## Development

A working C++ compiler toolchain is required to build the native extension.
Install dependencies and run the same core checks as CI with:

    bundle install
    bundle exec rake
    bundle exec rubocop
    bundle exec ncs-rubocop-conf-audit
    bundle exec bundle-audit check --update
    bundle exec yard stats --list-undoc --exclude 'ext/.*'
    bundle exec gem build baz.gemspec

The native C++ quality checks are also available as Rake tasks:

    bundle exec rake c:lint
    bundle exec rake c:coverage
    bundle exec rake c:sanitize

`c:lint` performs a clean C++11 rebuild with strict compiler warnings treated
as errors. `c:coverage` runs the specs against a GCC-instrumented extension and
writes HTML, Cobertura XML, and text reports under `coverage/cpp/`.
`c:sanitize` runs the specs with GCC AddressSanitizer and
UndefinedBehaviorSanitizer instrumentation, with undefined-behavior findings
terminating the process with a nonzero status. It preloads GCC's ASan runtime,
disables leak detection, and disables SimpleCov. Coverage and sanitizer checks
require Linux with a Ruby built using genuine GCC; coverage also requires
`gcovr`. CI runs all three checks on Linux/GCC with Ruby 3.4 and repeats
`c:lint` with Ruby 4.1 to catch changes in Ruby's C++ headers. You can also run
`c:lint` locally on macOS. Native coverage is report-only with no minimum threshold.

Each native quality task removes the installed extension and the current Ruby's
build directory and platform staging directory before rebuilding. A failed
configuration or compilation therefore leaves no previous installed binary to
load. Cleanup preserves other Ruby versions' build directories and unrelated
files in `tmp`. These tasks share the installed binary and staging directory;
run them sequentially within a checkout.

After a special-mode check, explicitly rebuild and test release mode:

    bundle exec rake c:release

`c:release` uses the same scoped cleanup and restores Ruby's normal compiler
flags. Ordinary incremental `bundle exec rake` reuses the configured mode;
changing `BAZ_NATIVE_MODE` alone does not invalidate its Makefile. Native checks
leave their selected mode in place so their reports and failures remain visible.
`gem build` only packages sources: it neither restores the local extension nor
tests installation of the resulting source gem.

## Contributing

1. Fork it
2. Create your feature branch (`git checkout -b my-new-feature`)
3. Commit your changes (`git commit -am 'Add some feature'`)
4. Push to the branch (`git push origin my-new-feature`)
5. Create new Pull Request
