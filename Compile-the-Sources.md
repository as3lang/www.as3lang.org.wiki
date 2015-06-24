You need to install the [Redtamarin SDK](http://download.redtamarin.com/)
to obtain `redshell` and `redbean`.

You need to have `Java` installed to be able to compile with
the **ActionScript Compiler** (ASC) as `redbean` reuse `asc.jar`
to compile code.

Once you have checked out the sources (or downloaded a zip archive)
```sh
$ git clone https://github.com/as3lang/www.as3lang.org.git www.as3lang.org.git
```
**note:** the root folder is `www.as3lang.org.git`

create a symlink for `redbean` in the root folder
```sh
$ ln -s /sdk/redtamarin/bin/redbean redbean
```

as an option to run tests, you can also create a symlink for `redshell` and `redshell_dd`
```sh
$ ln -s /sdk/redtamarin/runtimes/redshell/linux/64/redshell redshell
$ ln -s /sdk/redtamarin/runtimes/redshell/linux/64/redshell_dd redshell_dd
```

Compiling with redbean
----------------------

from the root folder
```sh
$ ./redbean
```

output
```sh
[redbean 1.0.0]
[run] build.as3

[compile] src/index.as

index.abc, 22827 bytes written

true

[done] in 928ms
```

if you want to see more details use the **verbose** mode
```sh
$ ./redbean -- -v
```

output
```sh
[redbean 1.0.0]
[exe] /sdk/redtamarin/bin/redbean
[arg] -v
[cwd] /work/misc/www.as3lang.org.git
[config]
var REDTAMARIN_SDK = "/sdk/redtamarin";
var showHelp = false
var showInformations = false;
var showEnvironment = false;
var quietMode = false;
var verboseMode = true;
var buildfile = "build.as3";
var configfile = "redbean.cfg";
var useDebugger = true;
[run] build.as3

[compile] src/index.as
[asc1] java -jar /sdk/redtamarin/lib/asc.jar -AS3 -md -strict -optimize -import /sdk/redtamarin/lib-abc/redtamarin.abc src/index.as

index.abc, 22827 bytes written

true

[done] in 838ms
```

Compiling with ASC
------------------

If for some reason you don't want to use redbean
here the full command line to compile with `asc.jar`
```sh
$ java -jar /sdk/redtamarin/lib/asc.jar -AS3 -md -strict -optimize -import /sdk/redtamarin/lib-abc/redtamarin.abc src/index.as
```

You would still need to download the Redtmarin SDK with this method.