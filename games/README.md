# 🎮 Мои игры (GitHub Pages)

Три однофайловые HTML5-игры без зависимостей. Работают офлайн и на мобильных.

| Игра | Папка | Онлайн (после включения Pages) |
|---|---|---|
| Neon Snake | `neon-snake/` | https://daniilaskevic714-max.github.io/neon-snake/ |
| Brick Blaster | `brick-blaster/` | https://daniilaskevic714-max.github.io/brick-blaster/ |
| Star Shooter | `star-shooter/` | https://daniilaskevic714-max.github.io/star-shooter/ |

## Публикация (через `gh`, одна команда на игру)

```bash
gh repo create neon-snake --public --source=games/neon-snake --push
gh repo create brick-blaster --public --source=games/brick-blaster --push
gh repo create star-shooter --public --source=games/star-shooter --push
```

Или вручную: GitHub → New repository с таким именем → загрузить файлы папки → Settings → Pages → Source: ветка `main`, папка `/ (root)` → Save.

## Честная роль этих репозиториев

Игры — тренировочный полигон и портфолио, а не «билет» в программу Claude for Open Source. Настоящая валюта там — принятые PR в чужие проекты и проекты, которыми пользуются люди (см. `../contrib/START.md`).
