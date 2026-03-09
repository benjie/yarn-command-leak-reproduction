If you `cd a && yarn run command` you'll get an error
(`Usage Error: Couldn't find a script named "command".`), as expected. But if
you `cd a && yarn run some:command` it will run `some:command` from `b`! The
script is "leaking" across package boundaries!

---

Apparently this is expected:

https://github.com/yarnpkg/berry/issues/3424

`:` defines a command as having a "global" scope in `yarn`.
