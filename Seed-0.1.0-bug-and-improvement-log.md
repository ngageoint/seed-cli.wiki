* ~Update the help doc to tab over the description for init when running `seed` without arguments~
* ~Add output when running `seed init` to indicate something has been done. Currently it appears like a no-op.~
* ~`seed init` generates a example with `system` type error code. This is not a valid type anymore.~
* ~`seed run` with 1 argument will no-op without indicating missing `-in` flag.~
* ~`seed run` help indicates -o flag is required. It should be shown in brackets (`[-o OUTPUT_DIRECTORY]`)~
* ~`seed run` with image name that doesn't exists spits out verbose error. We could probably just indicate image could not be found locally.~
* ~`seed run` with exit status matching a defined error code within `interface.errors` should print out the title and / or associated description matched.~
* ~`seed search` returns an archaic error when registry fails to respond. It should indicate connection failed.~
* ~~`seed search` fails on querying an unprotected Docker Distribution Registry (v2.6.2) with error: `Get /v2/_catalog?last=some-algo&n=100: unsupported protocol scheme ""`~~ Fixed while working on container yard issue
* ~`seed publish` doesn't include `-d` and `in` flags on the Usage line of help. The packaging and algorithm flags are also not up-to-date.~
* ~`seed publish` claims that an image name conflict exists when the registry cannot be contacted.~