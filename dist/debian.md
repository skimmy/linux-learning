# Debian

# Distribution and packet managers

## `apt`

### Package sources
Currently, the sources used by `apt` are listed in `.sources` files present in the `/etc/apt/sources.list.d` directory

## Debian backports [link](https://backports.debian.org/)

Backports are packages taken from the next (testing) Debian release. To enable sourcing from backports add the proper file in the `sources.list.d` directory. Here is an example taken from the [official guide](https://backports.debian.org/Instructions/).

```
Types: deb deb-src
URIs: http://deb.debian.org/debian
Suites: trixie-backports
Components: main
Enabled: yes
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg
```

Installation of package, including missing dependencies, can be done on `apt` with the command

```
apt install -t trixie-backports <package>
```

> [!note]
>
> By default backports are deactivated by default, which means that, unless specific commands like above are run, packages are installed from the stable source.