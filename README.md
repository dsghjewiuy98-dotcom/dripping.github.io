# dripping.github.io
@echo off
cd /d "%~dp0"

set "PY="
where py >nul 2>nul
if not errorlevel 1 set "PY=py -3"
if defined PY goto run

where python >nul 2>nul
if not errorlevel 1 set "PY=python"
if defined PY goto run

if exist "C:\Users\1\AppData\Local\Programs\Python\Python312\python.exe" set "PY=C:\Users\1\AppData\Local\Programs\Python\Python312\python.exe"
if defined PY goto run

echo Python not found. Install it from https://www.python.org/downloads/
pause
exit /b 1

:run
echo.
echo   Hook Tee - local server
echo   Open http://localhost:8000 in your browser
echo   For other devices on the same WiFi use http://YOUR_IP:8000
echo   Press Ctrl+C to stop
echo.
start "" http://localhost:8000
%PY% -m http.server 8000
pause

# Hook Tee — DDNet-подобный платформер

Небольшая 2D-игра в духе DDNet / Teeworlds: круглый Tee, инерционное движение,
двойной прыжок и физика крюка-кошки со свободным раскачиванием и подтягиванием.

## Запуск

Ничего собирать не нужно. Откройте `index.html` в современном браузере
(Chrome / Edge / Firefox / Safari).

Если браузер блокирует локальные скрипты, запустите любой статический сервер,
например:

```bash
python -m http.server 8000
```

и откройте `http://localhost:8000`.

Для Windows достаточно запустить `start-server.bat` — он сам найдёт Python,
откроет браузер и поднимет сервер на `http://localhost:8000`.

## Публикация в интернет (чтобы играли другие)

Открыть `index.html` двойным щелчком можно только у себя на компьютере.
Чтобы ссылка работала у всех, файлы нужно отдавать по HTTP с любого
статического хостинга. Содержимое папки `ddnet-clone` (а не сам zip) должно
лежать в корне сайта: `index.html`, `style.css`, `README.md`, `js/`, `assets/`.

### Вариант 1: GitHub Pages (бесплатно)

1. Зарегистрируйтесь на https://github.com и создайте **публичный** репозиторий,
   например `hooktee`.
2. Загрузите в него содержимое папки `ddnet-clone`: перетащите файлы и папки
   мышью в веб-интерфейс или через `git`. `index.html` должен быть в корне.
3. Зайдите в **Settings → Pages → Build and deployment**:
   **Source: Deploy from a branch**, ветка `main`, папка `/ (root)`, **Save**.
4. Через 1–2 минуты появится адрес `https://ВАС_НИК.github.io/hooktee/`.
   Отправьте его игрокам — больше ничего настраивать не нужно.

Обновление игры: просто загрузите изменённые файлы в репозиторий, сайт
пересоберётся автоматически.

### Вариант 2: Netlify Drop (быстрее всего)

Откройте https://app.netlify.com/drop и перетащите туда папку `ddnet-clone`.
Сразу появится временная ссылка вида `https://something.netlify.app`, которую
можно раздать. Можно привязать к ней свой аккаунт и постоянный адрес.

### Вариант 3: только для своей сети (WiFi)

Запустите `start-server.bat` (или команду `python -m http.server 8000` в папке
`ddnet-clone`). Узнайте свой локальный IP командой `ipconfig` в CMD — это
значение вида `192.168.1.5` в строке **IPv4-адрес**. Другие люди в той же сети
открывают `http://192.168.1.5:8000`. Если не подключается, разрешите Python
в брандмауэре Windows. Сервер работает, пока ваш компьютер включён.

### Что важно знать

- Рекорды хранятся в `localStorage` каждого браузера: у каждого игрока свой
  список лучших времён, общая таблица не синхронизируется.
- Режим «2 игрока» рассчитан на один компьютер. Для игры вместе через интернет
  в реальном времени нужен сервер с синхронизацией (WebSocket) — в этой версии
  его нет.

## Игроки

В меню можно ввести имена игроков и выбрать режим:

- **1 игрок** — классическая игра с мышью и клавиатурой.
- **2 игрока (один ПК)** — двое играют по очереди за одним компьютером.
  У каждого своё имя, цвет, счётчик смертей и встроенный лучший результат.
  Побеждает тот, кто первым коснётся финиша.

## Управление

### Игрок 1

| Клавиша | Действие |
| --- | --- |
| `A` / `D` (или `←` / `→` в одиночном режиме) | Движение с инерцией и air control |
| `Space` | Прыжок + один двойной прыжок в воздухе |
| ЛКМ (удерживать) | Выстрел крюком по курсору; свободное раскачивание |
| `W` / `S` (или `↑` / `↓` в одиночном режиме) | Подтянуть / отпустить канат крюка (можно подвестись вплотную к точке зацепа) |
| `R` | Быстрый рестарт карты |
| `Esc` | Пауза / меню настроек |

### Игрок 2 (только в режиме «2 игрока»)

| Клавиша | Действие |
| --- | --- |
| `←` / `→` | Движение |
| `↑` | Прыжок + двойной прыжок |
| `I` / `J` / `L` / `K` | Прицел крюка (вверх / влево / вправо / вниз) |
| **Правый Shift** (удерживать) | Выстрел крюком в направлении прицела |
| **Правый Ctrl** | Подтянуть канат |
| **Numpad0** (или `Insert`, `0`) | Отпустить канат |

Отпускание крюка мгновенно отцепляет его, сохраняя накопленную скорость. На крюке можно
свободно «вертеться» и менять длину каната — подтянись (`W` / правый `Ctrl`), чтобы
оказаться рядом с точкой зацепа, и отпусти/перебрось крюк дальше.

## Типы блоков

- **`#` синий** — обычный цепляемый блок.
- **`X` тёмный** — нецепляемый металл: крюк отскакивает с искрой.
- **`F` лёд** — замораживает Tee на ~2.2 с (нельзя двигаться и стрелять).
  Заморозка показана иконкой `assets/freeze-icon.png` на тайле и в HUD.
- **`T` оранжевый** — размораживает мгновенно.
- **`^` шипы** — мгновенный респавн на старте/последнем чекпоинте и сброс таймера.
- **`S` / `C` / `E`** — старт, чекпоинт, финиш.

Лучшее время каждой карты сохраняется в `localStorage` отдельно для каждого имени игрока.

## Встроенные карты

1. **Обучение** (72×18) — прыжки, первый крюк, нецепляемый блок.
2. **Паркур с крюком** (112×20) — маятники, стены и длинные пропасти.
3. **Качели** (140×20) — длинные раскачивания и контроль длины крюка.
4. **Вертикаль** (60×40) — подъём вверх: цепляйся и подтягивайся.
5. **Ледяная пещера** (150×22) — заморозка, шипы и точные зацепы.
6. **Хардкор** (132×22) — сложный микс шипов, льда и нецепляемых блоков.
7. **Небесный храм** (180×24) — прыжки по платформам и долгие переходы над пропастью.
8. **Ледяной марафон** (220×24) — многоступенчатый марафон: лёд, шипы и точные прыжки.

Название карты отображается в HUD и в списке меню вместе с описанием и рекордом.

## Структура

```
index.html          точка входа и разметка UI
style.css           HUD, меню, пауза, экран победы
assets/
  freeze-icon.png   иконка заморозки (тайлы F и подсказка в HUD)
js/
  audio.js          процедурные звуки (Web Audio API)
  levels.js         8 тайловых карт с названиями
  physics.js        коллизии, гравитация, трение, пружина крюка
  player.js         состояние и отрисовка Tee
  main.js           цикл, камера, ввод, рендер, интерфейс, 2 игрока
```

/* main.js — игровой цикл, камера, ввод, рендер и интерфейс. */
(function () {
  'use strict';

  const canvas = document.getElementById('game');
  const ctx = canvas.getContext('2d');
  const VIEW_W = canvas.width;   // 1280
  const VIEW_H = canvas.height;  // 720
  const T = Levels.TILE;
  const DT = Physics.C.FIXED_DT;
  const $ = id => document.getElementById(id);

  const ui = {
    hud: $('hud'), time: $('hud-time'), best: $('hud-best'), level: $('hud-level'),
    deaths: $('hud-deaths'), deaths2: $('hud-deaths2'), hudP2: $('hud-p2'),
    freezeHint: $('hook-hint'), freezeCount: $('freeze-count'),
    menu: $('menu'), levelList: $('level-list'), play: $('play-btn'),
    win: $('win-screen'), resultTime: $('result-time'), resultNote: $('result-note'),
    next: $('next-btn'), winMenu: $('menu-btn'),
    pause: $('pause-screen'), resume: $('resume-btn'), pauseMenu: $('pause-menu-btn'),
    sens: $('sens'), sensVal: $('sens-val'), volume: $('volume'), volumeVal: $('volume-val'),
    pSens: $('pause-sens'), pSensVal: $('pause-sens-val'),
    pVolume: $('pause-volume'), pVolumeVal: $('pause-volume-val'),
    playerName: $('player-name'), player2Name: $('player2-name'),
    gameMode: $('game-mode'), p2Row: $('p2-row'),
    p2ControlsHint: $('p2-controls-hint')
  };

  const settings = {
    sensitivity: parseFloat(localStorage.getItem('hooktee.sens') || '1'),
    volume: parseFloat(localStorage.getItem('hooktee.volume') || '0.6')
  };

  const game = {
    state: 'menu',
    mode: '1',
    levelIndex: 0,
    level: null,
    players: [],
    deaths: [0, 0],
    time: 0,
    timerRunning: false,
    accumulator: 0,
    lastFrame: 0,
    cam: { x: 0, y: 0 },
    mouse: { x: VIEW_W / 2, y: VIEW_H / 2 },
    keys: Object.create(null),
    p2Shift: false,
    p2Control: false,
    mouseDown: false,
    refire: [0, 0],
    particles: [],
    shake: 0,
    timeAlive: 0
  };

  let freezeImg = null;
  if (typeof Image !== 'undefined') {
    freezeImg = new Image();
    freezeImg.src = 'assets/freeze-icon.png';
  }

  /* ---------------- Утилиты ---------------- */

  function fmt(sec) {
    if (!isFinite(sec)) return '--:--.--';
    const m = Math.floor(sec / 60);
    const s = Math.floor(sec % 60);
    const cs = Math.floor((sec * 100) % 100);
    return String(m).padStart(2, '0') + ':' + String(s).padStart(2, '0') + '.' + String(cs).padStart(2, '0');
  }

  function activePlayers() { return game.players.filter(Boolean); }
  function primary() { return game.players[0] || null; }
  function p2() { return game.players[1] || null; }
  function isTwo() { return game.mode === '2'; }

  function playerName(i) {
    const el = i === 0 ? ui.playerName : ui.player2Name;
    const v = el && el.value ? el.value.trim() : '';
    return v || (i === 0 ? 'Игрок 1' : 'Игрок 2');
  }

  function bestKey(level) {
    return 'hooktee.best.' + level.id + '.' + playerName(0).toLowerCase();
  }

  function getBest(level) {
    const k = bestKey(level);
    let v = parseFloat(localStorage.getItem(k));
    if (!isFinite(v)) v = parseFloat(localStorage.getItem('hooktee.best.' + level.id));
    return isFinite(v) ? v : null;
  }

  function loadSettingsNames() {
    if (ui.playerName) ui.playerName.value = localStorage.getItem('hooktee.name1') || 'Игрок 1';
    if (ui.player2Name) ui.player2Name.value = localStorage.getItem('hooktee.name2') || 'Игрок 2';
    if (ui.gameMode) ui.gameMode.value = localStorage.getItem('hooktee.mode') || '1';
  }

  function saveNames() {
    localStorage.setItem('hooktee.name1', playerName(0));
    localStorage.setItem('hooktee.name2', playerName(1));
    localStorage.setItem('hooktee.mode', ui.gameMode ? ui.gameMode.value : '1');
  }

  function syncModeUI() {
    if (ui.p2Row) ui.p2Row.classList.toggle('hidden', !isTwo());
    if (ui.p2ControlsHint) ui.p2ControlsHint.classList.toggle('hidden', !isTwo());
    if (ui.hudP2) ui.hudP2.classList.toggle('hidden', game.state !== 'playing' || !isTwo());
  }

  function cloneLevel(src) {
    return {
      id: src.id, name: src.name, desc: src.desc, icon: src.icon, par: src.par,
      w: src.w, h: src.h, rows: src.rows.slice(),
      grid: src.grid.map(row => row.slice()),
      spawn: { x: src.spawn.x, y: src.spawn.y },
      finish: { x: src.finish.x, y: src.finish.y },
      checkpoints: src.checkpoints.map(c => ({ x: c.x, y: c.y }))
    };
  }

  function particle(x, y, vx, vy, life, color, size) {
    if (game.particles.length > 400) game.particles.shift();
    game.particles.push({ x, y, vx, vy, life, max: life, color, size: size || 3 });
  }

  function burst(x, y, count, color, speed) {
    for (let i = 0; i < count; i++) {
      const a = Math.random() * Math.PI * 2;
      const s = speed * (0.3 + Math.random() * 0.7);
      particle(x, y, Math.cos(a) * s, Math.sin(a) * s - 40, 0.4 + Math.random() * 0.5, color, 2 + Math.random() * 3);
    }
  }

  /* ---------------- Меню ---------------- */

  function buildLevelList() {
    ui.levelList.innerHTML = '';
    Levels.list.forEach((lv, i) => {
      const best = getBest(lv);
      const el = document.createElement('div');
      el.className = 'level-card' + (i === game.levelIndex ? ' active' : '');
      el.innerHTML = '<div class="level-icon">' + lv.icon + '</div>' +
        '<div class="level-info"><div class="level-name">' + (i + 1) + '. ' + lv.name + '</div>' +
        '<div class="level-desc">' + lv.desc + '</div></div>' +
        '<div class="level-best">' + (best !== null ? fmt(best) : '—') + '</div>';
      el.addEventListener('click', () => {
        game.levelIndex = i;
        buildLevelList();
      });
      ui.levelList.appendChild(el);
    });
  }

  function syncSettings() {
    ui.sens.value = settings.sensitivity;
    ui.pSens.value = settings.sensitivity;
    ui.sensVal.textContent = settings.sensitivity.toFixed(1);
    ui.pSensVal.textContent = settings.sensitivity.toFixed(1);
    ui.volume.value = settings.volume;
    ui.pVolume.value = settings.volume;
    ui.volumeVal.textContent = Math.round(settings.volume * 100) + '%';
    ui.pVolumeVal.textContent = Math.round(settings.volume * 100) + '%';
    Sound.setVolume(settings.volume);
  }

  function bindSlider(a, b, key) {
    const handler = e => {
      settings[key] = parseFloat(e.target.value);
      a.value = b.value = settings[key];
      syncSettings();
      localStorage.setItem('hooktee.' + (key === 'sensitivity' ? 'sens' : 'volume'), String(settings[key]));
    };
    if (a && b) { a.addEventListener('input', handler); b.addEventListener('input', handler); }
  }

  /* ---------------- Управление игрой ---------------- */

  function makePlayer(index, spawn) {
    const p = new Player({ x: spawn.x + (index === 0 ? -9 : 9), y: spawn.y });
    p.name = playerName(index);
    p.index = index;
    p.color = index === 0 ? '#eef5ff' : '#ffce85';
    p.aimX = p.x + (index === 0 ? 180 : -180);
    p.aimY = p.y - 30;
    p.aimAngle = index === 0 ? -0.15 : Math.PI + 0.15;
    p.hookHeld = false;
    p.jumpPressed = false;
    p.jumpReleased = false;
    p._aimDirX = index === 0 ? 1 : -1;
    p._aimDirY = -0.2;
    return p;
  }

  function loadLevel(index) {
    game.levelIndex = index;
    const src = Levels.get(index);
    game.level = cloneLevel(src);
    game.mode = ui.gameMode ? ui.gameMode.value : '1';
    saveNames();
    game.players = [makePlayer(0, game.level.spawn)];
    if (isTwo()) game.players.push(makePlayer(1, game.level.spawn));
    game.deaths = [0, 0];
    game.time = 0;
    game.timerRunning = false;
    game.particles.length = 0;
    game.shake = 0;
    game.refire = [0, 0];
    game.mouseDown = false;
    game.keys = Object.create(null);
    game.players.forEach(p => Physics.releaseHook(p));
    game.cam.x = game.level.spawn.x;
    game.cam.y = game.level.spawn.y;
    ui.level.textContent = (game.levelIndex + 1) + '. ' + src.name;
    ui.best.textContent = getBest(src) !== null ? fmt(getBest(src)) : '--:--.--';
    syncModeUI();
    updateHud();
  }

  function startGame() {
    Sound.init();
    syncModeUI();
    loadLevel(game.levelIndex);
    game.state = 'playing';
    ui.menu.classList.add('hidden');
    ui.win.classList.add('hidden');
    ui.pause.classList.add('hidden');
    ui.hud.classList.remove('hidden');
    syncModeUI();
  }

  function toMenu() {
    game.state = 'menu';
    ui.menu.classList.remove('hidden');
    ui.win.classList.add('hidden');
    ui.pause.classList.add('hidden');
    ui.hud.classList.add('hidden');
    buildLevelList();
  }

  function releaseAllHooks() {
    game.players.forEach(p => { if (p) { Physics.releaseHook(p); p.hookHeld = false; } });
    game.mouseDown = false;
    game.p2Shift = false;
    game.p2Control = false;
  }

  function togglePause() {
    if (game.state === 'playing') {
      game.state = 'paused';
      ui.pause.classList.remove('hidden');
      releaseAllHooks();
    } else if (game.state === 'paused') {
      game.state = 'playing';
      ui.pause.classList.add('hidden');
      game.lastFrame = performance.now();
    }
  }

  function finishLevel(winner) {
    const p = winner || primary();
    if (!p || game.state === 'win') return;
    activePlayers().forEach(pl => { pl.finished = true; Physics.releaseHook(pl); });
    game.timerRunning = false;
    Sound.finish();
    burst(p.x, p.y, 60, '#ffd76e', 320);

    const prev = getBest(game.level);
    let note = '';
    const winnerName = p.name || playerName(p.index || 0);
    if (prev === null || game.time < prev) {
      localStorage.setItem(bestKey(game.level), String(game.time));
      note = (isTwo() ? winnerName + ' победил! ' : '') + (prev === null ? 'Первый рекорд!' : 'Новый рекорд! −' + fmt(prev - game.time));
    } else {
      note = (isTwo() ? winnerName + ' финишировал! ' : '') + 'Лучший: ' + fmt(prev);
    }
    ui.resultTime.textContent = fmt(game.time);
    ui.resultNote.textContent = note;
    ui.best.textContent = getBest(game.level) !== null ? fmt(getBest(game.level)) : '--:--.--';
    ui.next.textContent = game.levelIndex < Levels.list.length - 1 ? 'СЛЕДУЮЩАЯ КАРТА' : 'В МЕНЮ';
    game.state = 'win';
    ui.win.classList.remove('hidden');
  }

  function die(p, idx) {
    if (!p || p._respawning) return;
    p._respawning = true;
    game.deaths[idx] = (game.deaths[idx] || 0) + 1;
    Sound.death();
    burst(p.x, p.y, 26, idx === 0 ? '#ff6b7d' : '#ffcc7a', 260);
    game.shake = Math.max(game.shake, 6);
    if (!isTwo() || idx === 0) {
      game.timerRunning = false;
      game.time = 0;
    }
    Physics.releaseHook(p);
    p.respawn();
    p.name = playerName(idx);
    p.color = idx === 0 ? '#eef5ff' : '#ffce85';
    p.index = idx;
    p.flash = 1;
    p.hookHeld = false;
    p._respawning = false;
    if (idx === 0) { game.cam.x = p.x; game.cam.y = p.y; }
    updateHud();
  }

  function updateHud() {
    ui.time.textContent = fmt(game.time);
    ui.deaths.textContent = String(game.deaths[0] || 0);
    if (ui.deaths2) ui.deaths2.textContent = String(game.deaths[1] || 0);
    if (ui.hudP2) ui.hudP2.classList.toggle('hidden', game.state !== 'playing' || !isTwo());
    const p1 = primary();
    const frozen = p1 && p1.frozen > 0;
    const p2f = isTwo() && p2() && p2().frozen > 0;
    ui.freezeHint.classList.toggle('hidden', !(frozen || p2f));
    if (frozen) ui.freezeCount.textContent = p1.frozen.toFixed(1);
    else if (p2f) ui.freezeCount.textContent = p2().frozen.toFixed(1);
  }

  /* ---------------- События физики ---------------- */

  function handleEvents(events, p, idx) {
    for (const e of events) {
      switch (e) {
        case 'hookFire': Sound.hookFire(); break;
        case 'hookAttach': Sound.hookAttach(); break;
        case 'hookBounce':
          Sound.hookBounce();
          burst(p.hook.bounceX, p.hook.bounceY, 10, '#ffe58c', 170);
          break;
        case 'jump': Sound.jump(); burst(p.x, p.y + p.radius, 5, '#a9c4e8', 90); break;
        case 'doubleJump':
          Sound.doubleJump(); burst(p.x, p.y + p.radius, 12, '#8be9ff', 160);
          break;
        case 'land': burst(p.x, p.y + p.radius, 4, '#94aac7', 70); break;
        case 'freeze': Sound.freeze(); burst(p.x, p.y, 14, '#a8e4ff', 120); break;
        case 'unfreeze': Sound.unfreeze(); burst(p.x, p.y, 12, '#ffd18c', 130); break;
        case 'checkpoint': Sound.checkpoint(); burst(p.x, p.y, 10, '#7dffb0', 140); break;
        case 'death': die(p, idx); break;
        case 'finish': finishLevel(p); break;
      }
    }
  }

  /* ---------------- Ввод ---------------- */

  // Приводим клавишу к единому виду. Используем и e.key, и e.code,
  // чтобы управление работало при любой раскладке клавиатуры.
  function keyAliases(e) {
    const out = [];
    if (e.key) out.push(String(e.key).toLowerCase());
    const codeMap = {
      KeyA: 'a', KeyD: 'd', KeyW: 'w', KeyS: 's', KeyR: 'r',
      KeyI: 'i', KeyJ: 'j', KeyK: 'k', KeyL: 'l',
      Space: ' ', ArrowLeft: 'arrowleft', ArrowRight: 'arrowright',
      ArrowUp: 'arrowup', ArrowDown: 'arrowdown',
      ShiftRight: 'shift_right', ShiftLeft: 'shift_left', Shift: 'shift',
      ControlRight: 'control_right', ControlLeft: 'control_left', Control: 'control',
      Numpad0: 'numpad0', Digit0: '0', Insert: 'insert'
    };
    const alias = codeMap[e.code];
    if (alias && out.indexOf(alias) === -1) out.push(alias);
    return out;
  }

  window.addEventListener('keydown', e => {
    const aliases = keyAliases(e);
    const k = aliases[0];
    if (aliases.indexOf(' ') !== -1 || aliases.indexOf('arrowup') !== -1 || aliases.indexOf('arrowdown') !== -1) e.preventDefault();
    if (k === 'escape') {
      if (game.state === 'playing' || game.state === 'paused') togglePause();
      return;
    }
    if (aliases.indexOf('r') !== -1 && (game.state === 'playing' || game.state === 'paused')) {
      const wasPaused = game.state === 'paused';
      loadLevel(game.levelIndex);
      if (wasPaused) togglePause();
      return;
    }
    if (e.repeat) return;

    if (aliases.indexOf(' ') !== -1) {
      const p1 = primary(); const p2p = p2();
      if (p1) p1.jumpPressed = true;
      if (p2p) p2p.jumpPressed = true;
    }
    if (aliases.indexOf('arrowup') !== -1 && p2()) p2().jumpPressed = true;
    aliases.forEach(a => { game.keys[a] = true; });
    if (aliases.indexOf('shift_right') !== -1) game.p2Shift = true;
    if (aliases.indexOf('control_right') !== -1) game.p2Control = true;
  });

  window.addEventListener('keyup', e => {
    const aliases = keyAliases(e);
    aliases.forEach(a => { game.keys[a] = false; });
    if (aliases.indexOf(' ') !== -1) {
      const p1 = primary(); const p2p = p2();
      if (p1) p1.jumpReleased = true;
      if (p2p) p2p.jumpReleased = true;
    }
    if (aliases.indexOf('arrowup') !== -1 && p2()) p2().jumpReleased = true;
    if (aliases.indexOf('shift_right') !== -1) game.p2Shift = false;
    if (aliases.indexOf('control_right') !== -1) game.p2Control = false;
  });

  window.addEventListener('blur', () => {
    game.keys = Object.create(null);
    releaseAllHooks();
    if (game.state === 'playing') togglePause();
  });

  function updateMouse(e) {
    if (!canvas.getBoundingClientRect) return;
    const rect = canvas.getBoundingClientRect();
    const scale = Math.min(rect.width / VIEW_W, rect.height / VIEW_H) || 1;
    const ox = (rect.width - VIEW_W * scale) / 2;
    const oy = (rect.height - VIEW_H * scale) / 2;
    game.mouse.x = (e.clientX - rect.left - ox) / scale;
    game.mouse.y = (e.clientY - rect.top - oy) / scale;
  }

  canvas.addEventListener('mousemove', updateMouse);
  window.addEventListener('mousemove', updateMouse);
  canvas.addEventListener('mousedown', e => {
    if (e.button !== 0 || game.state !== 'playing') return;
    e.preventDefault();
    Sound.init();
    updateMouse(e);
    game.mouseDown = true;
    const p = primary();
    if (p && !p.hookHeld) { p.hookHeld = true; game.refire[0] = 0; fire(p); }
  });
  window.addEventListener('mouseup', e => {
    if (e.button !== 0) return;
    game.mouseDown = false;
    const p = primary();
    if (p) { p.hookHeld = false; Physics.releaseHook(p); }
  });
  canvas.addEventListener('contextmenu', e => e.preventDefault());

  /* ---------------- Прицел и физика ---------------- */

  function getMouseWorld() {
    return {
      x: game.mouse.x - VIEW_W / 2 + game.cam.x,
      y: game.mouse.y - VIEW_H / 2 + game.cam.y
    };
  }

  function updateAim() {
    const p1 = primary();
    if (p1) {
      const raw = getMouseWorld();
      const s = settings.sensitivity;
      p1.aimX = p1.x + (raw.x - p1.x) * s;
      p1.aimY = p1.y + (raw.y - p1.y) * s;
      const adx = p1.aimX - p1.x, ady = p1.aimY - p1.y;
      if (Math.hypot(adx, ady) > 0.001) p1.aimAngle = Math.atan2(ady, adx);
    }

    const p2p = p2();
    if (p2p) {
      // P2 прицеливается клавишами I/J/L/K
      const ax = (game.keys['l'] ? 1 : 0) - (game.keys['j'] ? 1 : 0);
      const ay = (game.keys['k'] ? 1 : 0) - (game.keys['i'] ? 1 : 0);
      if (ax !== 0 || ay !== 0) {
        const len = Math.hypot(ax, ay) || 1;
        p2p._aimDirX = ax / len;
        p2p._aimDirY = ay / len;
      }
      p2p.aimX = p2p.x + p2p._aimDirX * 240;
      p2p.aimY = p2p.y + p2p._aimDirY * 240;
      p2p.aimAngle = Math.atan2(p2p._aimDirY, p2p._aimDirX);
    }
  }

  function fire(p) {
    if (game.state !== 'playing' || !p) return;
    updateAim();
    const events = [];
    Physics.fireHook(p, p.aimX, p.aimY, game.level, events);
    handleEvents(events, p, p.index);
  }

  function playerInput(p, idx) {
    if (idx === 0) {
      // В одиночном режиме стрелки дублируют WASD (как и раньше).
      // В режиме двух игроков стрелки принадлежат второму игроку.
      const solo = !isTwo();
      return {
        left: !!game.keys['a'] || (solo && !!game.keys['arrowleft']),
        right: !!game.keys['d'] || (solo && !!game.keys['arrowright']),
        jumpPressed: !!p.jumpPressed,
        jumpReleased: !!p.jumpReleased,
        reelIn: !!game.keys['w'] || (solo && !!game.keys['arrowup']),
        reelOut: !!game.keys['s'] || (solo && !!game.keys['arrowdown'])
      };
    }
    return {
      left: !!game.keys['arrowleft'],
      right: !!game.keys['arrowright'],
      jumpPressed: !!p.jumpPressed,
      jumpReleased: !!p.jumpReleased,
      reelIn: !!game.keys['control_right'] || (!!game.keys['control'] && game.p2Control),
      reelOut: !!game.keys['numpad0'] || !!game.keys['insert'] || !!game.keys['num0'] || !!game.keys['0']
    };
  }

  function update(dt) {
    game.timeAlive += dt;
    const list = activePlayers();
    if (game.state === 'playing' && list.length) {
      updateAim();

      for (let idx = 0; idx < list.length; idx++) {
        const p = list[idx];
        if (!p || p.finished) continue;

        if (idx === 1) {
          const wantHook = game.p2Shift || !!game.keys['shift_right'];
          if (wantHook && !p.hookHeld) { p.hookHeld = true; game.refire[1] = 0; fire(p); }
          if (!wantHook && p.hookHeld) { p.hookHeld = false; Physics.releaseHook(p); }
        } else {
          if (game.mouseDown && !p.hookHeld) { p.hookHeld = true; game.refire[0] = 0; fire(p); }
          if (!game.mouseDown && p.hookHeld) { p.hookHeld = false; Physics.releaseHook(p); }
        }

        const input = playerInput(p, idx);
        p.jumpPressed = false;
        p.jumpReleased = false;

        const events = [];
        Physics.step(p, game.level, input, DT, events);
        handleEvents(events, p, idx);

        if (!p._respawning && !p.finished) {
          if (p.hookHeld && !p.hook.firing && !p.hook.attached && p.hook.bounce <= 0) {
            game.refire[idx] = (game.refire[idx] || 0) + DT;
            if (game.refire[idx] > 0.22) { game.refire[idx] = 0; fire(p); }
          }
        }
        p.updateAnimation(DT);
      }

      const p1 = primary();
      const p2p = p2();
      const spawnDist = p1 ? Math.hypot(p1.x - game.level.spawn.x, p1.y - game.level.spawn.y) : 0;
      if (!game.timerRunning && spawnDist > T * 1.1) game.timerRunning = true;
      if (game.timerRunning) game.time += DT;

      let focusX = p1 ? p1.x : 0, focusY = p1 ? p1.y : 0;
      if (p2p) { focusX = p1.x * 0.7 + p2p.x * 0.3; focusY = p1.y * 0.7 + p2p.y * 0.3; }
      const raw = getMouseWorld();
      let offX = p1 ? (raw.x - p1.x) * 0.16 : 0;
      let offY = p1 ? (raw.y - p1.y) * 0.16 : 0;
      const offLen = Math.hypot(offX, offY);
      if (offLen > 150) { offX = offX / offLen * 150; offY = offY / offLen * 150; }
      let targetX = focusX + offX, targetY = focusY + offY;
      const halfW = VIEW_W / 2, halfH = VIEW_H / 2;
      const worldW = game.level.w * T, worldH = game.level.h * T;
      targetX = worldW > VIEW_W ? Physics.clamp(targetX, halfW, worldW - halfW) : worldW / 2;
      targetY = worldH > VIEW_H ? Physics.clamp(targetY, halfH, worldH - halfH) : worldH / 2;
      const k = 1 - Math.exp(-7 * dt);
      game.cam.x += (targetX - game.cam.x) * k;
      game.cam.y += (targetY - game.cam.y) * k;
    }

    for (let i = game.particles.length - 1; i >= 0; i--) {
      const q = game.particles[i];
      q.life -= dt;
      if (q.life <= 0) { game.particles.splice(i, 1); continue; }
      q.vy += 420 * dt;
      q.x += q.vx * dt;
      q.y += q.vy * dt;
      q.vx *= Math.exp(-2 * dt);
    }
    if (game.shake > 0) game.shake = Math.max(0, game.shake - dt * 22);
    updateHud();
  }

  /* ---------------- Рендер ---------------- */

  function drawBackground() {
    const grd = ctx.createLinearGradient(0, 0, 0, VIEW_H);
    grd.addColorStop(0, '#101a35');
    grd.addColorStop(0.6, '#162442');
    grd.addColorStop(1, '#1d3052');
    ctx.fillStyle = grd;
    ctx.fillRect(0, 0, VIEW_W, VIEW_H);

    const cam = game.cam;
    ctx.fillStyle = 'rgba(30, 48, 82, 0.55)';
    ctx.beginPath();
    ctx.moveTo(0, VIEW_H);
    for (let x = 0; x <= VIEW_W; x += 40) {
      const wx = x + cam.x * 0.18;
      const y = VIEW_H - 180 - Math.sin(wx * 0.006) * 45 - Math.sin(wx * 0.013) * 22;
      ctx.lineTo(x, y);
    }
    ctx.lineTo(VIEW_W, VIEW_H);
    ctx.closePath();
    ctx.fill();

    ctx.fillStyle = 'rgba(38, 60, 100, 0.45)';
    ctx.beginPath();
    ctx.moveTo(0, VIEW_H);
    for (let x = 0; x <= VIEW_W; x += 30) {
      const wx = x + cam.x * 0.4;
      const y = VIEW_H - 95 - Math.sin(wx * 0.009) * 30;
      ctx.lineTo(x, y);
    }
    ctx.lineTo(VIEW_W, VIEW_H);
    ctx.closePath();
    ctx.fill();
  }

  function drawTiles() {
    const lv = game.level;
    if (!lv) return;
    const Tl = Levels.TILE;
    const x0 = Math.max(0, Math.floor((game.cam.x - VIEW_W / 2) / Tl) - 1);
    const x1 = Math.min(lv.w - 1, Math.floor((game.cam.x + VIEW_W / 2) / Tl) + 1);
    const y0 = Math.max(0, Math.floor((game.cam.y - VIEW_H / 2) / Tl) - 1);
    const y1 = Math.min(lv.h - 1, Math.floor((game.cam.y + VIEW_H / 2) / Tl) + 1);

    for (let ty = y0; ty <= y1; ty++) {
      for (let tx = x0; tx <= x1; tx++) {
        const ch = lv.grid[ty][tx];
        if (ch === '.') continue;
        const x = tx * Tl, y = ty * Tl;
        const info = Levels.type(ch);

        if (info.solid) {
          ctx.fillStyle = info.color;
          ctx.fillRect(x, y, Tl, Tl);
          ctx.fillStyle = info.edge;
          ctx.fillRect(x, y, Tl, 3);
          ctx.fillRect(x, y, 3, Tl);
          if (ch === '#') {
            ctx.strokeStyle = 'rgba(140, 180, 230, 0.18)';
            ctx.lineWidth = 1;
            ctx.strokeRect(x + 0.5, y + 0.5, Tl - 1, Tl - 1);
          } else {
            ctx.strokeStyle = 'rgba(10, 14, 24, 0.5)';
            ctx.lineWidth = 2;
            ctx.beginPath();
            ctx.moveTo(x + 5, y + Tl - 5); ctx.lineTo(x + Tl - 5, y + 5);
            ctx.stroke();
          }
        } else if (ch === '^') {
          ctx.fillStyle = '#5c1d2d';
          ctx.fillRect(x, y + Tl - 7, Tl, 7);
          ctx.fillStyle = info.color;
          for (let i = 0; i < 3; i++) {
            const sx = x + i * (Tl / 3);
            ctx.beginPath();
            ctx.moveTo(sx, y + Tl - 5);
            ctx.lineTo(sx + Tl / 6, y + 4);
            ctx.lineTo(sx + Tl / 3, y + Tl - 5);
            ctx.closePath();
            ctx.fill();
          }
        } else if (ch === 'F') {
          ctx.fillStyle = 'rgba(120, 210, 255, 0.22)';
          ctx.fillRect(x + 1, y + 1, Tl - 2, Tl - 2);
          if (freezeImg && freezeImg.complete && freezeImg.naturalWidth !== 0) {
            ctx.drawImage(freezeImg, x + 2, y + 2, Tl - 4, Tl - 4);
          } else {
            ctx.strokeStyle = 'rgba(220, 248, 255, 0.85)';
            ctx.lineWidth = 1.5;
            ctx.beginPath();
            for (let i = 0; i < 3; i++) {
              const a = i * Math.PI / 3;
              ctx.moveTo(x + Tl / 2 - Math.cos(a) * 9, y + Tl / 2 - Math.sin(a) * 9);
              ctx.lineTo(x + Tl / 2 + Math.cos(a) * 9, y + Tl / 2 + Math.sin(a) * 9);
            }
            ctx.stroke();
          }
        } else if (ch === 'T') {
          ctx.fillStyle = 'rgba(255, 175, 80, 0.32)';
          ctx.fillRect(x + 1, y + 1, Tl - 2, Tl - 2);
          ctx.strokeStyle = 'rgba(255, 215, 130, 0.9)';
          ctx.lineWidth = 2;
          ctx.beginPath();
          ctx.moveTo(x + 7, y + Tl - 7); ctx.lineTo(x + Tl - 7, y + 7);
          ctx.moveTo(x + Tl - 7, y + Tl - 7); ctx.lineTo(x + 7, y + 7);
          ctx.stroke();
        } else if (ch === 'S' || ch === 'C' || ch === 'E') {
          drawZone(x, y, ch);
        }
      }
    }
  }

  function drawZone(x, y, ch) {
    const color = ch === 'S' ? '#6dff9e' : ch === 'C' ? '#7ec8ff' : '#ffd76e';
    ctx.fillStyle = ch === 'S' ? 'rgba(80, 255, 140, 0.15)' :
                    ch === 'C' ? 'rgba(120, 200, 255, 0.18)' : 'rgba(255, 215, 100, 0.20)';
    ctx.fillRect(x, y, T, T);
    ctx.strokeStyle = color;
    ctx.lineWidth = 2;
    ctx.strokeRect(x + 1, y + 1, T - 2, T - 2);
    ctx.fillStyle = color;
    ctx.font = 'bold 11px sans-serif';
    ctx.textAlign = 'center';
    ctx.fillText(ch === 'S' ? 'S' : ch === 'C' ? 'C' : 'F', x + T / 2, y + 21);
    if (ch === 'E') {
      for (let i = 0; i < 4; i++) {
        ctx.fillStyle = i % 2 ? '#1b2233' : '#ffe6a0';
        ctx.fillRect(x + i * (T / 4), y + 2, T / 4, 5);
      }
    }
  }

  function drawParticles() {
    for (const q of game.particles) {
      ctx.globalAlpha = Math.max(0, q.life / q.max);
      ctx.fillStyle = q.color;
      ctx.fillRect(q.x - q.size / 2, q.y - q.size / 2, q.size, q.size);
    }
    ctx.globalAlpha = 1;
  }

  function drawCrosshair() {
    if (game.state !== 'playing') return;
    const p1 = primary();
    if (!p1) return;

    // линия прицела P1
    ctx.strokeStyle = 'rgba(200, 230, 255, 0.14)';
    ctx.setLineDash([4, 8]);
    ctx.beginPath();
    ctx.moveTo(p1.x, p1.y);
    ctx.lineTo(p1.aimX, p1.aimY);
    ctx.stroke();
    ctx.setLineDash([]);

    const p2p = p2();
    if (p2p) {
      ctx.strokeStyle = 'rgba(255, 205, 130, 0.5)';
      ctx.setLineDash([3, 6]);
      ctx.beginPath();
      ctx.moveTo(p2p.x, p2p.y);
      ctx.lineTo(p2p.aimX, p2p.aimY);
      ctx.stroke();
      ctx.setLineDash([]);
      ctx.strokeStyle = '#ffce85';
      ctx.beginPath();
      ctx.arc(p2p.aimX, p2p.aimY, 7, 0, Math.PI * 2);
      ctx.stroke();
    }

    const s = p1.aimX, t = p1.aimY;
    ctx.save();
    ctx.translate(s, t);
    ctx.strokeStyle = game.mouseDown ? '#ffd76e' : '#e8f6ff';
    ctx.lineWidth = 1.6;
    ctx.beginPath();
    ctx.arc(0, 0, 8, 0, Math.PI * 2);
    ctx.moveTo(-14, 0); ctx.lineTo(-5, 0);
    ctx.moveTo(14, 0); ctx.lineTo(5, 0);
    ctx.moveTo(0, -14); ctx.lineTo(0, -5);
    ctx.moveTo(0, 14); ctx.lineTo(0, 5);
    ctx.stroke();
    ctx.fillStyle = ctx.strokeStyle;
    ctx.fillRect(-1, -1, 2, 2);
    ctx.restore();
  }

  function render() {
    ctx.setTransform(1, 0, 0, 1, 0, 0);
    drawBackground();
    if (!game.level || !activePlayers().length) return;

    let sx = 0, sy = 0;
    if (game.shake > 0) {
      sx = (Math.random() - 0.5) * game.shake;
      sy = (Math.random() - 0.5) * game.shake;
    }
    ctx.save();
    ctx.translate(VIEW_W / 2 - game.cam.x + sx, VIEW_H / 2 - game.cam.y + sy);
    drawTiles();
    drawParticles();
    activePlayers().forEach(p => p.draw(ctx, game.timeAlive));
    drawCrosshair();
    ctx.restore();

    const vg = ctx.createRadialGradient(VIEW_W / 2, VIEW_H / 2, VIEW_H * 0.35, VIEW_W / 2, VIEW_H / 2, VIEW_H * 0.85);
    vg.addColorStop(0, 'rgba(0,0,0,0)');
    vg.addColorStop(1, 'rgba(0,0,0,0.38)');
    ctx.fillStyle = vg;
    ctx.fillRect(0, 0, VIEW_W, VIEW_H);
  }

  /* ---------------- Главный цикл ---------------- */

  function frame(now) {
    if (!game.lastFrame) game.lastFrame = now;
    const frameDt = Math.min((now - game.lastFrame) / 1000, 0.1);
    game.lastFrame = now;

    if (game.state === 'playing') {
      game.accumulator += frameDt;
      let steps = 0;
      while (game.accumulator >= DT && steps < 24) {
        update(DT);
        game.accumulator -= DT;
        steps++;
        if (game.state !== 'playing') { game.accumulator = 0; break; }
      }
    } else {
      game.accumulator = 0;
      game.timeAlive += frameDt;
    }

    render();
    requestAnimationFrame(frame);
  }

  /* ---------------- Инициализация UI ---------------- */

  if (ui.playerName) ui.playerName.addEventListener('input', saveNames);
  if (ui.player2Name) ui.player2Name.addEventListener('input', saveNames);
  if (ui.gameMode) ui.gameMode.addEventListener('change', () => { saveNames(); syncModeUI(); });
  loadSettingsNames();
  syncModeUI();

  ui.play.addEventListener('click', startGame);
  ui.next.addEventListener('click', () => {
    if (game.levelIndex < Levels.list.length - 1) {
      game.levelIndex++;
      startGame();
    } else toMenu();
  });
  ui.winMenu.addEventListener('click', toMenu);
  ui.resume.addEventListener('click', togglePause);
  ui.pauseMenu.addEventListener('click', toMenu);

  bindSlider(ui.sens, ui.pSens, 'sensitivity');
  bindSlider(ui.volume, ui.pVolume, 'volume');
  syncSettings();
  buildLevelList();
  loadLevel(game.levelIndex);
  requestAnimationFrame(frame);
})();

/* player.js — состояние Tee, анимация глаз и ног, респавн, отрисовка. */
(function (global) {
  'use strict';

  const RADIUS = 13;

  function makeHook() {
    return {
      firing: false, attached: false, bounce: 0, bounceX: 0, bounceY: 0,
      tipX: 0, tipY: 0, anchorX: 0, anchorY: 0,
      dirX: 1, dirY: 0, travelled: 0, length: 0
    };
  }

  class Player {
    constructor(levelOrSpawn) {
      this.radius = RADIUS;
      const spawn = levelOrSpawn && levelOrSpawn.spawn ? levelOrSpawn.spawn : levelOrSpawn;
      this.reset(spawn);
    }

    reset(spawn) {
      this.x = spawn.x;
      this.y = spawn.y;
      this.vx = 0;
      this.vy = 0;
      this.onGround = false;
      this.doubleJump = true;
      this.jumpPhase = 0;
      this.facing = 1;
      this.aimAngle = 0;
      this.runPhase = 0;
      this.frozen = 0;
      this.freezeCooldown = 0;
      this.dead = false;
      this.finished = false;
      this.checkpoint = { x: spawn.x, y: spawn.y };
      this._cpCooldown = 0;
      this.hook = makeHook();
      this.flash = 0;
    }

    respawn() {
      const cp = this.checkpoint || { x: this.x, y: this.y };
      this.reset(cp);
    }

    updateAnimation(dt) {
      const speed = Math.hypot(this.vx, this.vy);
      if (this.onGround && speed > 25) this.runPhase += dt * (6 + speed * 0.035);
      else this.runPhase += dt * 1.5;
      if (this.jumpPhase > 0) this.jumpPhase = Math.max(0, this.jumpPhase - dt * 2.6);
      if (this.flash > 0) this.flash = Math.max(0, this.flash - dt * 3);
      if (this.freezeCooldown > 0) this.freezeCooldown = Math.max(0, this.freezeCooldown - dt);
    }

    /* Отрисовка в мировых координатах; ctx уже сдвинут камерой */
    draw(ctx, time) {
      const x = this.x, y = this.y, r = this.radius;
      const frozen = this.frozen > 0;
      const bob = this.onGround ? Math.sin(this.runPhase * 2) * 1.2 * Math.min(1, Math.abs(this.vx) / 150) : 0;
      const bodyY = y + bob;

      // Тело
      const grad = ctx.createLinearGradient(x - r, bodyY - r, x + r, bodyY + r);
      if (frozen) {
        grad.addColorStop(0, '#a8e4ff');
        grad.addColorStop(1, '#4d9ed6');
      } else if (this.flash > 0) {
        grad.addColorStop(0, '#ffffff');
        grad.addColorStop(1, '#ffb8c0');
      } else {
        const c = this.color || '#d7e4f5';
        grad.addColorStop(0, '#ffffff');
        grad.addColorStop(1, c);
      }
      ctx.fillStyle = grad;
      ctx.strokeStyle = frozen ? '#dff6ff' : '#7f97bb';
      ctx.lineWidth = 2;
      ctx.beginPath();
      ctx.arc(x, bodyY, r, 0, Math.PI * 2);
      ctx.fill();
      ctx.stroke();

      // Глаза, следящие за прицелом
      const look = Math.cos(this.aimAngle) * 3.2;
      const lookY = Math.sin(this.aimAngle) * 2.8;
      for (const side of [-1, 1]) {
        const ex = x + side * 5 + look * 0.8;
        const ey = bodyY - 3 + lookY;
        ctx.fillStyle = '#fff';
        ctx.beginPath();
        ctx.ellipse(ex, ey, 3.6, 4.3, 0, 0, Math.PI * 2);
        ctx.fill();
        ctx.fillStyle = '#18243a';
        ctx.beginPath();
        ctx.arc(ex + look * 0.55, ey + lookY * 0.55, 1.9, 0, Math.PI * 2);
        ctx.fill();
      }

      // Лёд
      if (frozen) {
        ctx.strokeStyle = 'rgba(230, 250, 255, 0.9)';
        ctx.lineWidth = 1.5;
        ctx.beginPath();
        ctx.moveTo(x - r, bodyY - 3); ctx.lineTo(x - 3, bodyY - r + 1);
        ctx.lineTo(x + 5, bodyY - 5); ctx.lineTo(x + r - 1, bodyY + 2);
        ctx.moveTo(x - r + 2, bodyY + 5); ctx.lineTo(x + 1, bodyY + r - 1);
        ctx.lineTo(x + r - 2, bodyY + 4);
        ctx.stroke();
      }

      // Имя игрока
      if (this.name) {
        ctx.save();
        ctx.fillStyle = 'rgba(232, 244, 255, 0.95)';
        ctx.font = 'bold 10px sans-serif';
        ctx.textAlign = 'center';
        ctx.textBaseline = 'bottom';
        ctx.fillText(this.name, x, bodyY - r - 8);
        ctx.restore();
      }

      // Канат крюка
      const h = this.hook;
      if (h.firing || h.attached || h.bounce > 0) {
        const tx = h.bounce > 0 ? h.bounceX : h.tipX;
        const ty = h.bounce > 0 ? h.bounceY : h.tipY;
        ctx.strokeStyle = h.attached ? '#ffd76e' : '#c9d6e8';
        ctx.lineWidth = h.attached ? 2.6 : 1.8;
        ctx.beginPath();
        ctx.moveTo(x, bodyY);
        if (h.attached) {
          const mx = (x + tx) / 2 + Math.sin(time * 12) * 2;
          const my = (y + ty) / 2 + Math.cos(time * 9) * 2;
          ctx.quadraticCurveTo(mx, my, tx, ty);
        } else {
          ctx.lineTo(tx, ty);
        }
        ctx.stroke();

        // Головка крюка / искра
        ctx.fillStyle = h.attached ? '#ffe89a' : (h.bounce > 0 ? '#fff3a0' : '#e6eefc');
        ctx.beginPath();
        if (h.attached) {
          ctx.moveTo(tx, ty - 6); ctx.lineTo(tx + 5, ty + 4);
          ctx.lineTo(tx, ty + 1); ctx.lineTo(tx - 5, ty + 4);
          ctx.closePath();
        } else {
          ctx.arc(tx, ty, h.bounce > 0 ? 4 : 3, 0, Math.PI * 2);
        }
        ctx.fill();

        if (h.bounce > 0) {
          ctx.strokeStyle = `rgba(255, 220, 120, ${h.bounce})`;
          ctx.lineWidth = 2;
          for (let i = 0; i < 5; i++) {
            const a = i * Math.PI * 2 / 5 + time * 6;
            ctx.beginPath();
            ctx.moveTo(tx + Math.cos(a) * 5, ty + Math.sin(a) * 5);
            ctx.lineTo(tx + Math.cos(a) * 11, ty + Math.sin(a) * 11);
            ctx.stroke();
          }
        }
      }
    }
  }

  global.Player = Player;
})(window);
