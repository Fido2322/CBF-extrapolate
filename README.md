# CBF Extrapolate
Extrapolate the frame with CBF.

Some codes are based on [Click-Between-Frames](https://github.com/theyareonit/Click-Between-Frames) and [Silicate](https://git.silicate.dev/silicate/silicate).

<img src="logo.png" width="150" alt="the mod's logo" />

## What does this mod do?
This mod is essentially a "Visual-Only Physics Bypass". It has absolutely no effect on in-game hitboxes or physical gameplay; it simply extrapolates the player's position and rotation during rendering to make the movement look smoother.

The name "CBF Extrapolate" was chosen mostly to attract interest (as a bit of clickbait). Although it was designed to eliminate micro-stutters and maximize responsiveness when used together with Click-Between-Frames (CBF), CBF is not actually required—the mod functions perfectly fine on its own.

## How is it different from Mega Hack's interpolation?
Standard frame interpolation, such as Mega Hack's implementation, relies on simple linear extrapolation/interpolation which does not match actual game physics. This mod, however, runs real game physics updates on a fake player object during the rendering phase while incorporating CBF input timestamps. This ensures the visual movement matches actual gameplay physics, significantly reducing perceived latency and input delay.
---

## Port na GD 2.2091 / Geode 6 (neoficialni)

Upravena verze puvodniho modu od square3ang (GPL-3.0, viz LICENSE).
Zmeny oproti originalu v2.3.6:
- `mod.json`: Geode 6.1.0, GD 2.2091 (Windows), vlastni ID `pitr.cbfextrapolate-port`
- `gd::vector` / `gd::unordered_map` -> `std::` (Geode 6 uz `gd::` kontejnery nema)
- prejmenovane cleny PlayerObject v 2.2091: `m_ringRelatedSet` -> `m_usedRings`, `m_jumpPadRelated` -> `m_touchedForceIds`
- `PlayLayer::init` ma v 2.2091 o jeden parametr mene
- odstraneny nepouzite pevne adresy funkci z 2.2081
