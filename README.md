# fcitx5-hangul-dvorakjs

Patch for fcitx-hangul that enables the use of my own dvorak-js 
layout without having to switch to the us layout when typing hangul.

## How to update when upstream is updated

When a new version of `fcitx5-hangul` is released:

1. Update `pkgver` in `PKGBUILD` to the new upstream version.

2. Build and install:

```
makepkg -si
```

**If patch fails, then**

1. Rebase the patch on the new upstream

2. Adjust code if needed

3. Commit the updated patch
