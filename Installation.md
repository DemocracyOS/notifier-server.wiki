This is a quick reference to get `notifier` up and running.

## Requirements

To get started with `notifier`, you will need to have:

* A running instance of [DemocracyOS](https://github.com/DemocracyOS/app) (version 0.9.0 and above); so you got something to notify users about ;)
* A [mandrill](https://mandrillapp.com) service instance.

## Install

### Unix and OS/X

- [Fork](http://help.github.com/articles/fork-a-repo) or clone this repository.
- `cd` to the project's location
- Based on the files under the `config` directory, create a `development.congig.js` to create your own configuration file (i.e.: `cp config/test.development.js config/development.config.js` and set up your custom values).
- Make sure DemocracyOS' MongoDB is running and reachable as configured in `config/development.config.js`.
- From the root path, run `make` (where `Makefile` is located).

### Windows

Not supported. Please address your complaints directly to Mr. Stallman.

## Running a production environment

1. Configure your [environment variables](https://github.com/DemocracyOS/notifier/wiki/Environment-variables) for production.
2. From the project's root path, you need to run `make` and you're all set.

If you're running other node services in the same server and you can't compromise `NODE_PATH` as an env variable, just prepend `NODE_PATH=.` to the `make` command.

## Notes/troubleshooting

You can check the current `Notifier` version running on `http://route-to-notifier/`

If something goes wrong you can always go back to a clean slate running `make clean`.

For users behind a corporate proxy, it's recommended to redirect `git clone` to https (git config --global url."https://".insteadOf git://) and set properly http and https proxy env.

Finally, check your [environment variables](https://github.com/DemocracyOS/notifier/wiki/Environment-variables) and read [Environments and config files](https://github.com/DemocracyOS/notifier/wiki/Environments-and-config-files) if something is not working properly.

## Creating custom notifications

Please refer to our [README.md](https://github.com/DemocracyOS/notifier/blob/development/README.md) for specific instructions and samples for custom notifications.