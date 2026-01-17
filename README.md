# fcitx5-hangul-dvorakjs

Patch for fcitx-hangul that enables the use of my own dvorak-js 
layout without having to switch to the us layout when typing hangul.

## How to update when upstream changes

### When Arch updates `fcitx5-hangul`:

1. Pull the new PKGBUILD:

```
pkgctl repo clone fcitx5-hangul
```

2. Update your PKGBUILD:

- bump pkgver

3. Try building:

```
makepkg
```

### Outcomes:

**If patch applies cleanly, then**

1. You’re done.

**If patch fails, then**

1. Rebase the patch on the new upstream

2. Adjust code if needed

3. Commit the updated patch
