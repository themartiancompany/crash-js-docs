[comment]: <> (SPDX-License-Identifier: AGPL-3.0)

[comment]: <> (----------------------------------------------------)
[comment]: <> (Copyright © 2024, 2025, 2026)
[comment]: <> (            Pellegrino Prevete)
[comment]: <> (All rights reserved)
[comment]: <> (----------------------------------------------------)

[comment]: <> (This program is free software: you can redistribute)
[comment]: <> (it and/or modify it under the terms of the)
[comment]: <> (GNU Affero General Public License as published)
[comment]: <> (by the Free Software Foundation, either version)
[comment]: <> (3 of the License.)

[comment]: <> (This program is distributed in the hope that it)
[comment]: <> (will be useful, but WITHOUT ANY WARRANTY;)
[comment]: <> (without even the implied warranty of)
[comment]: <> (MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.)
[comment]: <> (See the GNU Affero General Public License)
[comment]: <> (for more details.)

### Crash Javascript library functions

Here it follows a partial list of Crash Javascript
library functions with a brief description of what
they do and how to use it when not really immediate.

##### `_argv`

Returns `process.argv`.

##### `_argv_get`

Returns either a `process.argv`
processed through `yargs`
or one by `_argv_url_get`.

##### `_argv_url_get`

Returns a `process.argv` array obtained
from the URL the browser is currently at.

##### `_cache_get`

Returns as a string the path of the XDG user
cache directory.

##### `_cat`

Prints the content of a file.

##### `_cd`

Change directory. 

##### `_cfg_dir_get`

See
[`_config_dir_get`](
  Functions.md#_config_dir_get).

##### `_chown`

Alias for `fs.chownSync`.
For browsers it's just a stub as of now.

##### `_cmdline_check`

Returns true if the file which contains it
is named same as the argument.
In programs it's currently needed to tell
Node.js or the browser environment how
to parse command-line options.

##### `_config_dir_get`

Returns as a string the path of the XDG user
configuration directory.

##### `_cp`

Alias to `fs.cpSync`.

##### `_cwd`

See
[`_pwd`](
  Functions.md#_pwd)

##### `_dir_exists`

To be used in place of GNU Bash' `-d`,
i.e.:

```bash
if [[ -d "/path/to/directory" ]]; then
  echo \
    "The directory exists."
fi
```

```javascript
const
  _target_directory_exists =
    _file_exists(
      "/path/to/directory");
if ( _target_directory_exists ) {
  _echo(
    "The directory exists.");
}
```

```bash
_target_directory_exists="$(
  _file_exists \
    "/path/to/directory")"
if [[ "${_target_directory_exists}" == "y" ]]; then
  echo \
    "The directory exists."
elif [[ "${_target_directory_exists}" == "n" ]]; then
  echo \
    "The directory doesn't exist."
fi
}
```

In Bash is nice to read but it should not be
used because it's slower.

##### `_dirname`

Alias to `os.path.dirname`.

##### `_du`

Javascript implementation of GNU `du`.
By default it sets `block_size` to `1`,
while GNU `du` has `1024`.
So by default calling this function
is the same as calling `du -bs`,
while to obtain GNU `du` default
output one must run it with the
proper block size:

```javascript
const
  _block_size =
    1024;
const
  [ _size,
    _file_path ] =
    du(
      _file_path,
      _block_size);
```

It must be noted there's a small difference
in the bytes counted by this function
using `_stat` (which is fs.StatFileSync)
and GNU `du`.

I've opened a
[question about this](
  https://stackoverflow.com/questions/80019510/how-to-get-real-size-not-apparent-according-to-gnu-du-of-a-file-using-node-js)
on Stack Exchange but the community had it
deleted.
I've talked with Richard Stallman about the
issues I'm having on Stack Exchange
and he suggested to stop using it altogether.
I agree with him the platform is rogue,
but rewriting it from scratch
to make it undeletable and uncensorable
it's something which requires quite
an amount of time.

Anyway, the answer to that question is
to get the same behaviour of the
`--apparent-size` option one has to
use `lStatSync` rather than `statSync`.

What we got here is on Stack Overflow
you can't open Q&As when your user
is targeted.

Given the platform can't even be referenced
because archive.org doesn't correctly
archive Stack Overflow threads,
that platform is simply garbage at
this point.

I think it's a shame and unfortunately
Richard seems to be right saying no
good can ever come from there.

##### `_echo`

Alias to `console.log`.

##### `_echo2`

Alias to `console.error`.
Function's name etimology is

```bash
echo \
  "hooo" \
  1>&2
```

##### `_enumerate`

Javascript implementation
of the `enumerate`
[Python](
  https://python.org)
function.

```javascript
const
  _libcrash =
    await import(
      "libcrash-js)";
const
  _enumerate =
    _libcrash._enumerate;

function
  _enumerate_example(
    _list) {
  let
    _msg;
  for ( [ _index,
          _value ] of _enumerate(
                        _list) ) {
    _msg =
      `Item no. '${_index}`' is ` +
      `has value '${_value}'.`;
    _print(
      _msg);
  }
}

const
 _list = [
   "python",
   "javascript",
 ];
_enumerate_example(
  _list);
```

##### `_env`

Alias for `process.env`.
On browser environments it's
`process-browserify.env`.

##### `_exit`

Alias for `process.exit`.
On browser environments it's
`true` if input is `0` and
`false` if input is `1`.
It may become a `throw` in a later
version.

##### `_file_append`

To be used in place of `>>`.

##### `_file_read`

Alias for
[`_cat`](
  Functions.md#_cat).

##### `_file_write`

To be used in place of `>`.

##### `_fs_worker_start

In order for file system operations
to work in browser environments
this function needs to be run
in a program before running
the first read/write operation
in the program and it starts
the Web Worker which performs
OPFS synchronous operations.

```javascript
const
  _worker =
    await _fs_worker_start(
      "fs-worker.js");
```

#### `_get_cache`

See
[`_cache_get`](
  Functions.md#_cache_get).

#### `_get_config_dir`

See
[`config_dir_get`](
  Functions.md#_config_dir_get).

#### `_get_date_human`

Same as in Crash Bash.

#### `_get_lib`

See
[`_lib_get`](
  Functions.md#_lib_get).

#### `_get_usr`

See
[`_usr_get`](
  Functions.md#_usr_get).

##### `_globals`

Same as `_globals` in Crash Bash.

##### `_global_get`

Returns `global` on Node.js and
`window` in browsers.

##### `_homedir_get`

Returns home directory location
path for the given platform.

##### `_json_read`

To read JSON files into a variable.

##### `_lib_get`

Return the location of the system
libraries directory (i.e. `<usr>/lib`);
the value is obtained through
`ldconfig` so it seamlessly
works cross-platform.

##### `_ls`

Alias to `fs.readdirSync`.

##### `_mkdir`

Alias for `fs.mkdirSync`.

##### `_mktemp`

Javascript implementation of the
`mktemp` command.

##### `_msg_error`

Same as in Crash Bash.

##### `_msg_info`

Same as in Crash Bash.

##### `_os_tmpdir`

##### `_path_join`

Join paths.

#### `_print`

Alias for `console.log`.
See also
[`echo`](
  Functions.md#_echo).

##### `_pwd`

Prints current directory.

##### `_range`

Equivalent to `range` in Python.

##### `_realpath`

Equivalent to `realpath` in Bash,
prints the real path of a file
in the file system resolving links.
For OPFS it's `_path.resolve`.

##### `_require`

Asynchronous `require` override;
it allows to load modules both
from `<usr>/lib/node_modules/<module-name>`
and LHS' canonical `<usr>/lib/<module-name>`.

To use this function, the library must be loaded with `import`
rather than with `require` and the module in which
it's used must have `sourceType: "module"` key-value
in its `package.json`.

```javascript
const
  _libcrash_module =
    await import(
      "crash-js");
const
  _libcrash =
    _libcrash_module.default;
const
  _require =
    _libcrash_module._require;
```

##### `_rm`

Alias for `fs.rmSync`.

##### `_run`

Javascript implementation of `_run` from the
[Crash Bash](
  https://github.com/themartiancompany/crash-bash)
library, so a function which allows to call
functions, spawn or run external processes
or programs synchronously or asynchronously,
with or without a timeout.

##### `_seq`

Equivalent to `seq` in Bash.

##### `_sleep`

Equivalent to `sleep` in Bash.

##### `_source`

See
  [`require`](
    Functions.md#_require)

##### `_spawn`

Synchronous spawn.

##### `_spawn_async`

Aynchronous spawn.

##### `_split`

The `_split` function from the
[`tmcsplit`](
  https://github.com/themartiancompany/tmcsplit)
The Martian Company's GNU Split Javascript
implementation module.

##### `_stat`

Return file system info for a file.

##### `_to_bash_ass_array`

Converts an object into a
Bash associative array.
Clearly its compatible only with objects
with maximum depth one.

##### `_usr_get`

Return the location of the user
tree directory (i.e. `<usr>`).


##### `_yargv_get`

Returns a Yargs digested `process.argv`.


[Documentation homepage](
  README.md)

This document is released under the terms of the
GNU Affero General Public License version 3.
