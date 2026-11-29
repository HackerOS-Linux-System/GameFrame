# GameFrame 0.5 (HackerScript)

Kompozytor Wayland w trybie kiosku dla gier (styl Steam Gaming Mode) na starszym sprzęcie.
Przepisany z Rust/Smithay na **HackerScript + Bit.hk + volcan** (fasada nad Louvre 3.0). Apache-2.0.

## Struktura (workspace Bit.hk)
| Członek | Zawartość | Testowalny bez Louvre |
|---|---|---|
| `util` | parsowanie, napisy, pliki | tak |
| `gpu` | detekcja AMD/Nvidia/Intel, quirki | tak |
| `input` | skróty i akcje | tak |
| `overlay` | model HUD/menu/toastów | tak |
| `conf` | config TOML, telemetria, lock/stop | tak |
| `core` | pętla kompozytora na volcan, rysowanie HUD | tylko type-check |
| `cli` | `gameframe start|stop|status|gpu-info|config` | tylko type-check |
| `tests` | ~70 asercji (`tests/cmd/main.hcs`) | tak |

Wymaga `../volcan` (jako sąsiedni katalog) i kompilatora `hackerc`/`bit`. Budowa: `bit build`.

## Ograniczenia (uczciwie)
- Brak VRR i HDR (Louvre ich nie ma) – ustawienia są ignorowane z ostrzeżeniem.
- Brak limitu FPS w kompozytorze – eksportowane są tylko `DXVK_FRAME_RATE` i `MANGOHUD_CONFIG`.
- Brak wyboru GPU/PRIME ze skryptu; `drm_device` służy tylko diagnostyce.
- HUD pokazuje częstotliwość odświeżania wyjścia (Hz), nie FPS gry.
- Skróty nie są „połykane” – gra też widzi Super+Esc; przy otwartym menu fokus klawiatury jest zdejmowany.
- Przełączanie VT nie jest zaimplementowane.
- `core` i `cli` zostały tylko skompilowane/sprawdzone typami – **nie uruchomiłem** ich na prawdziwym DRM/Louvre.

## Skróty domyślne
Super+Esc – menu/HUD · Ctrl+Alt+Backspace – zakończ sesję · Super+Print – zrzut do `~/Pictures`.
Własne: sekcja `[input.bindings]` (`examples/config.toml`).
