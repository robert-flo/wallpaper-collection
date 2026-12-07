# Wallpaper Collection

Colección personal de wallpapers estáticos, animados (MP4) y archivo de temas para escritorios Wayland / Linux.

## Estructura

```text
wallpaper-collection/
├── 0..44.(jpg|png|webp)            # Wallpapers curados (slots principales, con variantes 10A/10B/10C)
├── A001..A033-<nombre>.(jpg|png)   # Serie de anime curada (normalizada a ~2133x1200)
├── <tema>__<archivo>.ext           # Wallpapers promovidos desde el backlog
├── video/                          # Live wallpapers optimizados (1080p @ 30 FPS sin audio)
└── backlog/<tema>__<archivo>.ext   # Backlog de wallpapers (55 sets de temas, deduplicados)
```

## Resumen

- **Wallpapers curados (raíz):** 144 archivos
- **Live wallpapers (`video/`):** 19 videos (ver `video/README.md`)
- **Backlog (`backlog/`):** 573 wallpapers únicos provenientes de 55 temas (nombres normalizados a `backlog/<tema>__<archivo>` en minúsculas ASCII sin espacios)
