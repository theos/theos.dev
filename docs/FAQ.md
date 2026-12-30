---
title: FAQ
layout: docs
---

## All of my package versions contain `+debug` now! How do I stop this?
By default, Theos favors the use of debug builds over release builds. Debug builds provide more information for debuggers, allow for debug logging with HBLogDebug(), and color the syslog, making your log(s) easier to spot in the sea of other messages.

To disable debug mode, pass `DEBUG=0` as part of your command line to `make`. This will, among other things, remove the build number from your project’s version string. It’s worth noting that debug mode is also disabled when you make a release build with FINALPACKAGE=1.

## Where’s the `theos` symlink?
Theos has opted to stop using this symlink by default for a few reasons. First, there are a fair number of “noisy” files dropped in the root of a project by standard Theos; this fork prefers to have as few of those as possible (and you may have noticed some are now stashed into the `.theos` directory). Second, this can be very different between developers and even between each of a developer’s devices as Theos can be located anywhere. Lastly, it's easy to unintentionally commit this symlink to source control or not know that this shouldn’t be committed to source control.

Of course, this does mean that you have to export `$THEOS` in your environment. This should be done in your shell’s profile or environment script (for instance `~/.bash_profile` or `~/.zshrc`) to ensure it’s always set and you don’t have to worry about it. It might look like this:

```bash
export THEOS=/usr/local/theos
```

If this is undesirable, you can tell NIC to revert to symlinking `theos`:

```console
$ echo 'link_theos = "1"' >> ~/.config/theos/nicrc
```

See [here](/docs/NIC.html#nicrc) for more details on `nicrc`.

## How do I use Swift in my projects?
This information has moved to the [Swift](/docs/Swift.html) page.

## How do I avoid checking the device IP address before every install?
A device's Wi-Fi IP address can change. Its Bonjour name stays the same, so you can point an SSH host alias at that name and reuse the alias for every install.

Add a host entry to `~/.ssh/config`:

```sshconfig
Host iphone
  HostName <device-name>.local
  User root
```

`HostName` can be a hostname (such as the device's `.local` Bonjour name) or an IP address. Use whichever stays reachable for your device.

Then set `THEOS_DEVICE_IP` to the alias. Keep a default in your shell profile or in [`~/.config/theos/rc.mk`](/docs/Configuration.html#config-file):

```bash
export THEOS_DEVICE_IP=iphone
```

Leave `THEOS_DEVICE_PORT` unset unless you need to override the port SSH would use. Keep the device address out of the project Makefile so other people can build the project.

## How do I install to more than one device?
Add an SSH host alias for each device in `~/.ssh/config`:

```sshconfig
Host iphone-se
  HostName iPhone-SE.local
  User root

Host iproxy
  HostName localhost
  Port 2222
  User root
```

`HostName` can be a hostname (such as the device's `.local` Bonjour name) or an IP address. Set `THEOS_DEVICE_IP` to the alias of the device you want to use. Keep a default in your shell profile or in [`~/.config/theos/rc.mk`](/docs/Configuration.html#config-file):

```bash
export THEOS_DEVICE_IP=iphone-se
```

To target a different device for a single command, pass the alias to `make`:

```bash
make do THEOS_DEVICE_IP=iproxy
```

Leave `THEOS_DEVICE_PORT` unset when the alias already sets `Port`. A value in the environment overrides the port from SSH config.

To install the last built package on several devices, loop over the aliases:

```bash
for device in iphone-se iproxy; do
  make install THEOS_DEVICE_IP="$device"
done
```

Keep device addresses out of the project Makefile so other people can build the project.

## Installing to a device that only accepts `ssh-rsa` fails. How do I fix it?
OpenSSH 8.8 and later disable the SHA-1 `ssh-rsa` signature algorithm by default, which includes macOS 13 Ventura and newer. Older jailbreak SSH servers, such as Cydia's OpenSSH 6.7p1 or Dropbear older than 2020.79, only support `ssh-rsa`, so `make install` fails to connect.

Add a host entry to `~/.ssh/config` and point `THEOS_DEVICE_IP` at its alias:

```sshconfig
Host legacy-iphone
  HostName <device-name>.local
  User root
  HostKeyAlgorithms +ssh-rsa
  PubkeyAcceptedAlgorithms +ssh-rsa
```

`HostName` can be a hostname (such as the device's `.local` Bonjour name) or an IP address. Use whichever stays reachable for your device.

```bash
export THEOS_DEVICE_IP=legacy-iphone
```

Scoping the algorithms to one host keeps the weaker signature algorithm off for every other server. Modern devices, such as those on Procursus-based jailbreaks, don't need these options.
