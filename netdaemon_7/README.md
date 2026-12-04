# NetDaemon V7 (.NET 11)

NetDaemon lets you write Home Assistant automations in C#. V7 runs on .NET 11
and supports `aarch64` and `amd64`.

## Upgrading from V6

V7 installs separately from V6. Copy the settings you want to keep and use the
new default application folder, `/config/netdaemon7`.

For compiled apps, install the .NET 11 SDK, retarget your project to `net11.0`,
and use the NetDaemon packages and code generator that match the add-on
version. Publish your app again, copy the complete publish output to the app
folder, and set **Application assembly** to your app's entry DLL.

Stop V6 before starting V7 with the same automations to avoid running them twice.

## Documentation

- [NetDaemon documentation](https://netdaemon.xyz)
- [NetDaemon releases](https://github.com/net-daemon/netdaemon/releases)
