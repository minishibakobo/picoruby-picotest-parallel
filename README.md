# picoruby-picotest-parallel

Runs the test classes of
[picoruby-picotest](https://github.com/picoruby/picoruby/tree/master/mrbgems/picoruby-picotest)
in parallel.

Picotest runs every test class in a VM process of its own. `Picotest::Runner#run_parallel` keeps up
to `jobs` of those processes running at the same time, and starts the next class as soon as one
finishes. It prints the same summary as `Picotest::Runner#run`, and returns the error count.

It runs where `Picotest::Runner` runs: on the PicoRuby host VM (`PICORB_PLATFORM_POSIX`) and on
CRuby. It uses `IO.popen` and `IO.select`. It adds methods to `Picotest::Runner` and uses the
runner's internals, and it is tested with PicoRuby at the version in `pico.yml`.

## Installation

On the PicoRuby host VM, add the gem to your build config next to `picoruby-picotest`, pinned to a
commit of this repository:

```ruby
conf.gem core: 'picoruby-picotest'
conf.gem github: 'minishibakobo/picoruby-picotest-parallel', checksum_hash: '<commit of minishibakobo/picoruby-picotest-parallel>'
```

On CRuby, put the `mrblib` directories of picoruby-picotest and of this gem on the load path.

## Usage

Write a script such as `run_tests.rb`:

```ruby
require "picotest"
require "picotest-parallel"

exit Picotest::Runner.new("fullpath/to/test/directory").run_parallel(jobs: 4)
```

Run it on the host VM, or on CRuby:

```console
picoruby run_tests.rb
ruby -I path/to/picoruby/mrbgems/picoruby-picotest/mrblib -I path/to/picoruby-picotest-parallel/mrblib run_tests.rb
```

As with `run`, the `RUBY` environment variable names the VM that runs each test class.

`jobs` is how many test classes run at the same time. Anything other than a positive Integer raises
`ArgumentError`. `Picotest::Runner.new` takes the same options as when you call `run`.

Tests that run at the same time must not share files, ports or other resources.

As with `run`, the standard error of each class goes to `<tmpdir>/<class name>_error`.
`run_parallel` differs from `run` in these points:

- A class whose VM exits non-zero is reported under "crash in loading", and the other classes of
  the same file still run.
- A class whose result JSON does not parse is reported as a crash of that class.
- `Running: <command>` and the output of a class are printed together when the class finishes.
- A run in which no test judged or skipped anything is an error: it prints `No test judged anything` and
  returns 1.
- Class results in the summary keep the order the classes were found in.

## Development

The repository is a project of [`pico`](https://github.com/minishibakobo/picoruby-selfhost), which needs PicoRuby 4.1.0.
The versions are in `pico.yml` and `pico.lock`. `run_parallel` is also tested on the CRuby in `.ruby-version`, the
`ruby` on `PATH`.

```console
picorake test   # or rake test
bundle install
picorake lint
```

## License

MIT (see `LICENSE`).
