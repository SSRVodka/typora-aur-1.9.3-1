
An Unofficial AUR Repo for Official Typora 1.9.3-1 (Old Version Mirror) 

Please visit [typora.io](https://typora.io) for latest version.

```typescript
const pkgname = 'typora-voxel193';
```

This package supports configuring startup options for Typora: `$XDG_CONFIG_HOME/typora-flags.conf`.

For example, add the following flags to the configuration file `typora-flags.conf` to resolve the issue where the Rime input method does not work in Hyprland:

```conf
--ozone-platform-hint=auto
--enable-wayland-ime
```


## How to Install?

```bash
git clone https://github.com/SSRVodka/typora-aur-1.9.3-1.git
cd typora-aur-1.9.3-1
makepkg -si
```
