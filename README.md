# Paranoia SCP-RP — кастомный загрузочный экран

Загрузочный экран GMod на GitHub Pages: слайдшоу + музыка + инфо о сервере.

## Структура
```
index.html        ← страница (готова)
img/  1.jpg 2.jpg 3.jpg 4.jpg   ← твои кадры (положи сюда)
audio/ ambient.mp3 (+ опц. ambient.ogg)   ← фоновая музыка
```

## Шаги

1. **Положи ассеты:**
   - кадры в `img/` (любые имена, но тогда поправь массив `IMAGES` в `index.html`);
   - трек в `audio/ambient.mp3`. Держи музыку < ~3-4 МБ — грузится по каналу игрока.
   - картинки сожми (JPG, ширина ~1920, вес кадра < 400 КБ) — иначе слайдшоу не успеет прогрузиться.

2. **Залей на GitHub:**
   ```
   git init
   git add -A
   git commit -m "Paranoia loading screen"
   git branch -M main
   git remote add origin https://github.com/BansheeGIT/paranoia-loading.git
   git push -u origin main
   ```
   (создай пустой репозиторий `paranoia-loading` на GitHub заранее)

3. **Включи Pages:** репозиторий → Settings → Pages → Source: `Deploy from a branch` → Branch: `main` / `/ (root)` → Save.
   Через минуту страница будет на:
   `https://bansheegit.github.io/paranoia-loading/`

4. **Пропиши в `server.cfg`** (на игровом сервере):
   ```
   sv_loadingurl "https://bansheegit.github.io/paranoia-loading/"
   ```

5. **Перезапусти сервер**, зайди — увидишь свой экран при загрузке.

## Заметки
- GMod сам добавит к URL параметры (`gamemode`, `mapname`, `maxplayers`, `servername`) — страница их читает и показывает.
- Живой % загрузки GMod странице не отдаёт — поэтому полоска «бесконечная» (анимация).
- Если музыка не заиграла сама — это политика автоплея CEF; она стартует по первому движению мыши/клику. На загрузочном экране GMod автоплей обычно работает.
- Тексты брифинга и ссылки (Discord/Правила) меняются в `index.html` (массив `TIPS` и блок `.links`).
