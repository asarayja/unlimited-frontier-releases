# Unlimited Frontier

Unlimited Frontier is a free Windows program that reads Red Dead Redemption 2's own archives and
shows the whole world in 3D, with nothing exported first: the ground, the buildings, the trees
and the props as their models with the game's textures, water, and the land far away. Select,
move, copy and delete what stands in it as in CodeWalker, build interiors (MLOs) and buildings of
your own, and write the result as a resource for RedM. The game's archives are only ever read.

- **Website and guide:** https://asarayja.github.io/unlimited-frontier-releases/
- **Download:** [Releases](https://github.com/asarayja/unlimited-frontier-releases/releases/latest): `UnlimitedFrontier-0.1.0-win-x64.zip` (Windows 10/11, 64-bit; unpack and start `UnlimitedFrontier.exe`, nothing to install)
- **Support:** the Unlimited Discord, https://discord.gg/uaASPkghXu

You need Red Dead Redemption 2 for PC installed. The program finds it and sets itself up the
first time it starts.

This repository holds the releases and the website (`docs/`, served by GitHub Pages). It does not
hold the source code. The site is available in 12 languages; its texts are in `i18n-src/`,
`node tools/build.js` makes `docs/i18n.js` and `docs/index.html` from them and
`node tools/check-i18n.js` checks that every language has every key.

The program is not signed, so Windows SmartScreen may warn the first time. Click **More info**,
then **Run anyway**, after checking that the file came from the release page.

## Licence

Free to use, also commercially; what you make with it is yours. The program may be downloaded
only from this repository's release page. See [LICENSE](LICENSE) and
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Unlimited-Reforge is not affiliated with
Rockstar Games, Take-Two or Cfx.re.
