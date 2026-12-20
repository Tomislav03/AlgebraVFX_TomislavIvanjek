## DZ1 - Spell hit (FX_SpellHitImpact)

**Efekt:** efekt pogotka čarolije za temu "Wizard / Fantasy magic"

**Događaj:** igračeva magija je pogodila metu

**Referenca:** https://www.youtube.com/watch?v=sH5X0RpPbpM (NOTE : samo faze efekta, ne cijeli stil)

**Faze:**
- Akcija (0, 0.15s) : Flash -> kratki bijelo - plavi bljesak 
- Potvrda (0, 0.5s) : Sparks -> iskre koje izliječu iz točke pogodtka, naglo koče i gase se / nestaju 
- Posljedica (0.05 - 1.05s) : Glints -> magic zvjezdice koje dva puta zatrepnu te krenu lebdjeti prema gore i nestajati 
- Slijeganje (0.05 - 0.85s) : Mist -> magic oblak koji se širi oko pogodtka, polako se diže i nestaje

| Sloj | Uloga | Ključni modul |
|------|-----------------|---------------|
| Flash | glavni trenutak / bljesak | Burst 1, trajanje 0.15 s, Start Size 2, nasumična rotacija, Size over Lifetime 0.5 → 1, Billboard, Additive |
| Sparks | sila hit-a | Burst 30, Shape Sphere (r 0.1), Start Speed 5–10, Start Lifetime 0.1–0.5 s, Limit Velocity (1, Dampen 0.2), Stretched Billboard, Size over Lifetime 1 → 0, Additive |
| Glints | magic zvjezdice koje ostaju u zraku | Burst 30, Shape Sphere (r 0.5), Start Lifetime 0.5–1 s, Start Size 0.1–0.3, Velocity over Lifetime (Y 0.5), Limit Velocity, Size over Lifetime 0 → 1 → 0.45 → 0.65 → 0 (dvostruki treptaj), Additive |
| Mist | magic oblak, tamna pozadina - čitljivost na svjetlijoj pozadini | Burst 3, Shape Sphere (r 0,2), Start Size 1–1.5, Start Lifetime 0.8 s, Velocity over Lifetime (Y 0.3), Rotation over Lifetime, Size over Lifetime 0.5 → 1, Color over Lifetime alfa → 0, Alpha Blend|

**Varijanta:** FX_SpellHitImpact_Fire – heavy fire hit. Promijenjeno: root skaliran 1.5 puta (sa 2 na 3, cijeli efekt je 1.5x veći), vatrena paleta umjesto plave (narančasti bljesak, žar, vatrene čestice, tamni dim), dodan novi sloj – narančasti udarni val (Shockwave: Burst 1, Size over Lifetime 0.1 → 1, Additive), Sparks preimenovan u Embers: Burst 40 u dva vala (Cycles 2, Interval 0.1 s), Start Lifetime 0.4–0.9 s, negativni Gravity (-0.3) pa se žar diže, Noise (0.5 / 1.5) pa treperi, Glints → vatrene čestice (meki okrugli materijal, Start Size 0.08–0.18, Start Lifetime 0.8–1.2 s, Velocity Y 1.2), Mist preimenovan u Smoke: tamnosmeđi dim (#2A1A14) koji se diže (Velocity Y 0.8), Start Size 1,4–2, Start Lifetime 1.3 s. Varijanta traje ~30 % dulje od osnovnog efekta koji traje ~1.05 s

**Izvori:** Texture pack (https://kronbits.itch.io/particle-pack), AI korišten pri provjeri zahtjeva DZ1 i pri pisanju ovog README-a

## Projekt - plan
**Tema igre:** Wizard / Fantasy magic

**Paleta:** bijela, svijetlo/tamno plava, crveno/narančasta

**Efekti:** 
- Glavni - magic portal
- Povratna informacija - udar čarolije u metu (DZ1)
- Ambijent - efekt baklje
- Ekran - low HP efekt (pulsirajući rubovi ekrana)
