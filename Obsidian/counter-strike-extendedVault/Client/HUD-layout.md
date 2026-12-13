# HUD layout (кастомизация позиций HUD)

Parent: [[Index]] | Domain: [[Client/cs16-client]]

## Назначение
Система пользовательской настройки позиций и масштаба элементов HUD (HP, броня, патроны, деньги,
таймер и др.) через внешний текстовый файл `scripts/HudLayout.txt`. Обычные якоря используют
пиксели экрана, а `bottom_row` масштабирует координаты вместе с нижней панелью.
Опциональный параметр `scale` растягивает цифры и иконки элемента. Без файла поведение
идентично ванильному CS 1.6.

Источник проектной настройки — `src/cse/cstrike/scripts/HudLayout.txt`. Скрипт
`tools/install_hud_layout.ps1` устанавливает его в `runtime/cstrike/scripts/`; этот шаг
также выполняется в конце `build-cse.cmd`.

Тот же файл содержит необязательные блоки `HudDecorations` и `ScoreboardStyle`: первый задаёт
линии/затемнения/панели, второй — geometry/colors таблицы матча (см. [[Client/HUD-Scoreboard]]).
Оба блока можно редактировать визуально через `tools/hud-editor` (см. [[Tooling/hud-editor]]).
Редактор показывает ориентировочные габариты реального HUD, включая правую точку привязки для
патронов/денег. Все 20 HUD-блоков редактора имеют поля `anchor` и `scale`; масштаб применяется в
игре к их спрайтам, числам, тексту и геометрии стека.

## Точки кода

| Файл | Что |
|------|-----|
| `src/cs16-client/cl_dll/hud.h` | `enum HudAnchor` (9 значений, сетка 3×3), `enum HudDecorationType`, `struct HudDecoration`, `struct HudLayoutSlot`, поля `CHudBase::m_szLayoutId/m_iLayoutX/m_iLayoutY/m_eLayoutAnchor/m_bLayoutOverridden/m_flLayoutScale`, методы `GetLayoutPos()`, `GetLayoutScale()`, `CHud::LoadLayout()`, `CHud::GetLayoutSlot()`, `CHud::DrawDecorations()`, `CHud::m_LayoutDecorations`, `CHud::m_LayoutSlots`, `CHud::hud_layout_reload` |
| `src/cs16-client/cl_dll/hud_layout.cpp` | `ResolveAnchoredPos()` (общая anchor-математика, две независимые оси), `g_LayoutAnchorNames[]` + `Layout_ParseAnchor()` (таблица имён и алиасов), `g_LayoutSlotNames[]` + `Layout_IsSlotName()`, `CHudBase::GetLayoutPos()`, `CHud::GetLayoutSlot()`, `Decoration_ResolveTopLeft()`, независимый парсер `CHud::LoadLayout()` для `HudDecorations`/`ScoreboardStyle`, `CHud::DrawDecorations()` |
| `src/cs16-client/cl_dll/hud.cpp` | Регистрация cvar `hud_layout_reload`, вызов `LoadLayout()` в конце `CHud::Init()` |
| `src/cs16-client/cl_dll/hud_redraw.cpp` | Проверка `hud_layout_reload` в `CHud::Think()`; вызов `DrawDecorations()` в начале `CHud::Redraw()`, перед циклом отрисовки HUD-элементов |
| `src/cs16-client/cl_dll/include/draw_util.h` + `draw_util.cpp` | `DrawUtils::SPR_DrawAdditiveScaled()`/`SPR_DrawHolesScaled()` — общий `SPR_DrawScaledMode()` с параметром кадра, ручной textured quad через `pTriAPI` (`SpriteTexture`+`RenderMode`+`Begin/TexCoord/Vertex/End`; **не** через `pfnSPR_DrawGeneric`, см. «Известные грабли»); `DrawConsoleStringScaled()` и scaled-метрики для текста |
| `src/cs16-client/extras/HudLayout.txt` | Образец файла с комментариями |
| `src/cse/cstrike/scripts/HudLayout.txt` | Текущая проектная настройка, устанавливаемая в runtime |
| `tools/install_hud_layout.ps1` | Идемпотентная установка файла в `runtime/cstrike/scripts/` |
| `tools/hud-editor/` | Визуальный веб-редактор: `index.html` + `editor.css` + `editor.js` (см. [[Tooling/hud-editor]]) |

## Как это работает

1. Каждый элемент в своём `Init()` вызывает `strlcpy(m_szLayoutId, "Name", sizeof(m_szLayoutId))`
   ДО `gHUD.AddHudElem(this)`.
2. После регистрации всех элементов `CHud::Init()` вызывает `LoadLayout()`, который читает
   `scripts/HudLayout.txt` (через `gEngfuncs.COM_LoadFile`), ищет записи по `m_szLayoutId`
   в `m_pHudList` и применяет `(x, y, anchor, scale)`, выставляя `m_bLayoutOverridden = true`.
3. В `Draw()` элемент вычисляет **дефолтную** позицию (как в ванилле) и вызывает:
   - `GetLayoutPos(x, y, defaultX, defaultY)` → если override есть, возвращает абсолютную
     позицию с учётом якоря; иначе `(defaultX, defaultY)`.
   - `GetLayoutScale()` (или `m_flLayoutScale` напрямую) → множитель размера, 1.0 по умолчанию.
4. Масштабирование спрайтов: `DrawUtils::SPR_DrawAdditiveScaled(spr, x, y, prc, destW, destH, r,g,b)`
   рисует ручной textured quad через `pTriAPI` (`SpriteTexture` + `RenderMode(kRenderTransAdd)` +
   `Begin(TRI_QUADS)`/`TexCoord2f`/`Vertex3f`/`End`), растягивая спрайт до произвольных `w,h`.
   Числа — через `DrawHudNumber*(... scale)`, обычный текст — через
   `DrawConsoleStringScaled()` и `ConsoleString*Scaled()`. Для текстового режима используется
   Xash Mobile API `pfnDrawScaledCharacter`; при его отсутствии текст остаётся обычного размера,
   а геометрические части блока всё равно масштабируются.
5. В рантайме: `hud_layout_reload 1` в консоли → `CHud::Think()` перечитывает файл и сбрасывает cvar.

### Известные грабли: блендинг при масштабировании спрайтов

Первая версия `SPR_DrawAdditiveScaled()` использовала движковый `pfnSPR_DrawGeneric()` — он рисует
через `R_DrawStretchPic()`, который **игнорирует** `pTriAPI->RenderMode()` (тот влияет только на
`TRI_`-геометрию) и чьи параметры `blendsrc/blenddst` — мёртвый код (`#if 0`) в этой сборке движка
(`engine/client/dll_int/cl_game.c`). Результат — спрайты рисовались непрозрачным квадом вместо
additive-прозрачных глифов. Исправлено переходом на ручной `pTriAPI`-quad (см. выше) — тот же
паттерн, что уже использовался в `CBaseParticle.cpp`/`hud_spectator.cpp`.

## Поддерживаемые элементы

| ID | Файл Draw | Что задаёт layout | Scale |
|----|-----------|-------------------|-------|
Отсутствие записи в файле — значимое состояние: элемент рисуется по своему дефолту. Для части
элементов дефолт вычисляется в рантайме и константой не выражается (столбец «Дефолт»), поэтому
редактор по умолчанию их не пишет — см. [[Tooling/hud-editor]].

| `Health` | `cl_dll/health.cpp` | позиция иконки cross + числа HP | да — растяг cross + цифр |
| `Battery` | `cl_dll/battery.cpp` | позиция иконки брони + числа | да |
| `Ammo` | `cl_dll/ammo.cpp` | правый край блока патронов + базовая Y | да — цифры, bar, ammo-иконка |
| `AmmoSecondary` | `cl_dll/ammo_secondary.cpp` | правый край + Y для вторичного боезапаса | да — иконка, цифры, разделители и вертикальные интервалы |
| `Money` | `cl_dll/hud/money.cpp` | правый край блока денег + Y | да — dollar, plus/minus, число |
| `Timer` | `cl_dll/hud/timer.cpp` | позиция левого верхнего угла таймера | да — stopwatch + цифры + colon |
| `XPBar` | `cl_dll/hud/xpbar.cpp` | **нижний центр** полосы прогрессии; блок растёт вверх | да — текст, полоса и popup |
| `Flashlight` | `cl_dll/flashlight.cpp` | правый край + Y фонарика | да — корпус, луч и уровень энергии |
| `DeathNotice` | `cl_dll/death.cpp` | правый край + Y верхней строки killfeed | да — спрайты, текст и расстояния строк |
| `StatusBar` | `cl_dll/statusbar.cpp` | базовый отступ слева + отступ снизу | да — текст и расстояния строк |
| `TeamBar` | `cl_dll/hud/teambar.cpp` | **центр** блока счёта по X + верх ленты по Y | да — слоты, зазоры и цифры счёта |
| `Scoreboard` | `cl_dll/hud/scoreboard.cpp` | центр overlay (или переданный bounds `showscoreboard2`) | да — панель, строки, аватары и adaptive fit |
| `Radar` | `cl_dll/hud/radar.cpp` | левый верхний угол коробки радара; точки и текст локации следуют за ней | да — спрайт, радиус и маркеры |
| `WeaponMenu` | `cl_dll/ammo.cpp` (`DrawWList`) | левый верхний угол блока выбора оружия. **Слот**, не элемент | да — bucket'ы, картинки оружия, рамка выбора, ammo bar, зазоры |
| `StatusIcons` | `cl_dll/status_icons.cpp` | **низ** колонки иконок (стек растёт вверх) | да — иконки и зазоры стека |
| `Scenario` | `cl_dll/hud/scenario.cpp` | позиция иконки сценария (бомба/заложники) | да — иконка и цепочка с Timer по умолчанию |
| `AmmoHistory` | `cl_dll/ammohistory.cpp` | **правый нижний угол** истории подбора (стек растёт вверх). **Слот**, не элемент | да — иконки, числа и зазоры стека |
| `ProgressBar` | `cl_dll/hud/timer.cpp` (`CHudProgressBar`) | левый верхний угол полосы; с заголовком — угол текста, полоса строкой ниже | да — текст, ширина/высота полосы и заполнение |
| `SayText` | `cl_dll/saytext.cpp` | левый верхний угол первой строки чата | да — текст, переносы и расстояния строк |
| `Train` | `cl_dll/train.cpp` | позиция панели управления вагонеткой | да — спрайт панели |

### Дефолты, которые нельзя записать в файл

| ID | Почему |
|----|--------|
| `WeaponMenu` | `m_Radar.m_hRadar.rect.right + 10` — зависит от спрайта радара и разрешения |
| `Scenario` | `gHUD.m_Timer.m_right` — фактический правый край таймера, известен только после его отрисовки в этом кадре |
| `ProgressBar` | `ScreenWidth/4`, `ScreenHeight*2/3` — доли экрана, которых нет в сетке якорей |
| `SayText` | `Y_START` пересчитывается на каждое сообщение из `line_height` и режима наблюдателя |
| `Train` | `ScreenWidth/3` — доля экрана |

Остальные элементы дефолт выражают якорем точно: `Radar` → `0 0 top_left`,
`StatusIcons` → `5 0 center_left`, `AmmoHistory` → `0 0 bottom_right`.

## Слоты (`HudLayoutSlot`)

`m_szLayoutId` — поле `CHudBase`, поэтому виджет, не являющийся зарегистрированным элементом, его
не имеет. Таких два: меню выбора оружия рисует `CHudAmmo::DrawWList()` (id этого элемента уже занят
значением `"Ammo"`), а история подбора — `HistoryResource gHR`, вообще не наследник `CHudBase`.

Записи, чей id входит в белый список `g_LayoutSlotNames[]` (`hud_layout.cpp`), попадают в
`CHud::m_LayoutSlots` и читаются через
`CHud::GetLayoutSlot( name, x, y, defaultX, defaultY, scale = NULL )`. Id вне белого списка
по-прежнему даёт `Con_DPrintf` — иначе опечатка в имени элемента молча превращалась бы в слот,
который никто не читает. Параметр `scale` — необязательный указатель: `WeaponMenu` и
`AmmoHistory` передают его и масштабируют весь блок.

## Масштабирование текста

`SayText`, `StatusBar` и `DeathNotice` используют общий `DrawUtils::DrawConsoleStringScaled()`,
а заголовок `ProgressBar` — `DrawHudString(..., scale)`. При доступном Xash Mobile API эти
вызовы используют `pfnDrawScaledCharacter` и scaled-метрики для выравнивания и переноса. Если
API недоступен, текстовый слой безопасно возвращается к обычному размеру; спрайты, прогресс-бары
и интервалы блока всё равно используют `scale`.

## ScoreboardStyle

`ScoreboardStyle` — отдельный необязательный блок с geometry (`width`, `row_height`,
`header_height`, `avatar_size`, `padding`, `row_gap`, `section_gap`, `corner_radius` и ширины
столбцов), RGBA-цветами (`scrim_color`, `panel_color`, `row_color`, `border_color`, `ct_color`,
`t_color`, `self_color`, `text_color`, `muted_color`) и `dead_alpha`. Defaults совпадают с CS2
preset в [[Client/HUD-Scoreboard]]. При `hud_layout_reload 1` тема сначала сбрасывается, поэтому
удаление ключа или целого блока не оставляет старое значение; некорректные числа clamp'ятся.
Блок можно разместить до или после `HudDecorations`.

## Формат `HudLayout.txt`

```
// Editor preview resolution: 2560x1440 (game uses its current screen resolution).
// EditorGroups: [{"name":"HP-блок","members":["el:Health","el:Battery","dec:1"]}]
"HudLayout"
{
    "Health"        "10"   "40"  "bottom_left"   "1.5"
    "Battery"       "120"  "40"  "bottom_left"   "1.5"
    "Ammo"          "20"   "40"  "bottom_right"  "1.5"
    "Money"         "20"   "75"  "bottom_right"  "1.3"
    "Timer"         "0"    "35"  "center"        "1.3"
}

"HudDecorations"
{
    "Shade" "0"  "0"  "top_left" "1920" "36" "0"  "0"  "0"  "140" "0"
    "Line"  "10" "40" "top_left" "300"  "2"  "255" "140" "0" "255" "0"
    "Panel" "10" "50" "top_left" "220"  "70" "20" "20" "20" "200" "12"
}

"ScoreboardStyle"
{
    "width" "960"
    "row_height" "36"
    "header_height" "40"
    "avatar_size" "28"
    "padding" "14"
    "row_gap" "2"
    "section_gap" "10"
    "corner_radius" "8"
    "status_width" "84"
    "kills_width" "56"
    "deaths_width" "56"
    "ping_width" "72"
    "scrim_color" "0,0,0,72"
    "panel_color" "11,16,23,232"
    "row_color" "22,29,39,210"
    "border_color" "84,96,112,120"
    "ct_color" "86,164,255,96"
    "t_color" "229,183,78,96"
    "self_color" "255,255,255,34"
    "text_color" "238,242,247"
    "muted_color" "153,164,179"
    "dead_alpha" "112"
}
```

Каждая запись `HudLayout` = 4 обязательных токена + 1 опциональный: `"id" "x" "y" "anchor" ["scale"]`.
Scale — float, по умолчанию 1.0 (1.5 = +50% к размеру, 0.75 = −25%). Комментарии вне
`"HudLayout { ... }"` не поддерживаются (используйте закомментированные строки-образцы в файле —
они просто не матчатся с id элементов).

Комментарии-метаданные редактора (`COM_ParseFile` пропускает `//`, игра их не видит):

| Комментарий | Что хранит |
|-------------|-----------|
| `// Editor preview resolution: WxH` | Размер холста для повторного открытия в редакторе |
| `// EditorGroups: [...]` | Именованные группы элементов (одна строка JSON). Элементы — `el:<Id>`, декорации — `dec:<индекс в блоке HudDecorations>`; индекс маппится в рантайм-uid при загрузке. Битый JSON и несуществующие члены молча отбрасываются |

### Якоря

Для `Health`, `Battery`, `Timer`, `Ammo` и `Money` доступен `bottom_row`. Координаты задают
центр карточки относительно середины нижнего края, положительный Y направлен вверх.
В `cl_dll/hud_layout.cpp` функция `RowScale()` вписывает полосу шириной 960 в экран,
увеличивая её на высоких разрешениях максимум в 1,5 раза. `CHudBase::CenterRowContent()`
центрирует содержимое без отрисовки фона. В редакторе область выравнивания 168×58, для двух счётчиков
боезапаса — 248×58. Поле `scale` дополнительно масштабирует содержимое. Редактор
`tools/hud-editor/editor.js` учитывает размеры карточек при перемещении и выравнивании.
Выбор обычного якоря отключает карточку и возвращает пиксельное позиционирование.

Полная сетка 3×3, имя читается «вертикаль_горизонталь», одиночное `center` = центр по обеим осям:

| | left | center | right |
|-|------|--------|-------|
| **top** | `top_left` | `top_center` | `top_right` |
| **center** | `center_left` | `center` | `center_right` |
| **bottom** | `bottom_left` | `bottom_center` | `bottom_right` |

Оси резолвятся независимо (`ResolveAnchoredPos()` — два отдельных `switch`): по каждой оси
значение это либо отсчёт от края (`…_left` / `top…`), либо отступ от противоположного края
(`…_right` / `bottom…`), либо знаковое смещение от центра (`…_center` / `center…`). Привязка к
центральной половине держит элемент у своей части экрана на любом разрешении — в отличие от
`center` с большим смещением, которое «уезжает» при смене разрешения.

`Layout_ParseAnchor()` дополнительно принимает алиасы: написание без подчёркивания
(`topright`, `bottomleft`, …) и обратный порядок `center_top` / `center_bottom` / `left_center` /
`right_center`. Неизвестное имя → `top_left`.

Блок `HudDecorations` необязателен (если его нет в файле — декораций просто нет). Каждая запись —
фиксированные 11 токенов: `"Type" "x" "y" "anchor" "w" "h" "r" "g" "b" "a" "radius"`. `radius`
игнорируется для `Line`/`Shade`, используется только `Panel`.

## Декорации (необязательные элементы)

В отличие от 9 обязательных HUD-элементов, декорации — произвольный список, не привязанный ни к
каким `CHudBase`. Хранятся в `CHud::m_LayoutDecorations` (`CUtlVector<HudDecoration>`), рисуются
`CHud::DrawDecorations()`, вызываемым в начале `CHud::Redraw()` **до** цикла по
`HUDLIST`/`CHudBase::Draw()` — поэтому декорации всегда оказываются под текстом и иконками любого
HUD-элемента (порядок отрисовки = порядок в файле, никакого отдельного z-поля нет).

| Type | Рендер | Назначение |
|------|--------|------------|
| `Line` | один `FillRGBABlend(x,y,w,h,r,g,b,a)` | тонкий прямоугольник-разделитель (тонкая `w` или `h` — выбор пользователя, отдельного поля ориентации нет) |
| `Shade` | один `FillRGBABlend(x,y,w,h,r,g,b,a)` | полупрозрачный блок затемнения |
| `Panel` | средняя полоса на всю ширину + `radius` строк сверху/снизу с инсетом по формуле окружности (`inset = radius - floor(sqrt(radius² - dy²))`) | подложка под текст со скруглёнными (пиксельный срез) углами |

`Panel` **не** использует TriAPI — только построчные `FillRGBABlend`, чтобы не наступить на грабли
с блендингом, описанные выше для `SPR_DrawAdditiveScaled`. `x/y/anchor` резолвятся той же
anchor-математикой, что и HUD-элементы (`ResolveAnchoredPos()` в `hud_layout.cpp`, общая для
`CHudBase::GetLayoutPos()` и `Decoration_ResolveTopLeft()`); прямоугольник всегда растёт вправо/вниз
от резолвнутой точки, независимо от якоря.

## Ограничения

- Для стандартной сетки 3×3 координаты заданы в **сырых пикселях** экрана. На разных
  разрешениях лейаут выглядит по-разному — это сознательный выбор. Scale, напротив, применяется
  к размеру элемента, а не к координате. Смягчить это можно выбором якоря: элемент, привязанный
  к `top_center`/`bottom_center`/`center_*` с небольшим смещением, остаётся у своей части экрана
  при смене разрешения.
- Якорь задаёт только точку привязки, но обычно **не** центрирует блок по его ширине: у `top_center`
  с `x = 0` элемент начинается от центра и растёт вправо (для right-aligned элементов — влево).
  Исключения — `TeamBar` и `XPBar`, которые сами трактуют layout point как горизонтальный центр.
  Для остальных элементов, которые нужно визуально отцентрировать, задайте `x = -w/2`; это
  константа, от разрешения она не зависит. То же касается декораций (`Decoration_ResolveTopLeft()`
  не зеркалит по w/h).
- В редакторе выбирайте фактическое разрешение игрового окна (`ScreenWidth × ScreenHeight`),
  иначе якоря и декорации будут визуально смещены. Для текущего `runtime/cstrike/video.cfg`
  используется пресет `2560×1440`; выбранный размер сохраняется в комментарии файла.
  См. [[Tooling/hud-editor]].
- Для right-aligned элементов (`Ammo`, `Money`, `Flashlight`, `DeathNotice`) семантика `x` =
  «правый край блока», поэтому естественны якоря с горизонталью `right`. Иные якоря работают, но
  блок будет расти влево от точки привязки.
- HP и броня исторически на одной `y` и разнесены по `x` вручную. При свободном позиционировании
  возможно наложение — ответственность пользователя через `HudLayout.txt`.
- Scale поддерживается всеми 20 HUD-блоками, включая оба слот-виджета (`WeaponMenu` и
  `AmmoHistory`). Для текстовых блоков итоговый размер букв зависит от наличия
  `pfnDrawScaledCharacter` в Mobile API движка; позиция, переносы и геометрия блока учитывают
  масштаб всегда.
- `Radar` живёт в двух системах координат: `FillRGBA` — движковый `pfnFillRGBA`, принимает
  HUD-координаты (пространство `ScreenWidth`), а `Draw2DQuad` — реальные пиксели, поэтому
  `DrawColoredTexture()` домножает на `gHUD.m_flScale`. Смещение из layout прибавляется **до**
  этого умножения (`BlipX()`/`BlipY()` в `radar.cpp` — единственное место конвертации). Ничего
  производного от layout не кэшируется в `VidInit()`: `hud_layout_reload` перезапускает
  `LoadLayout()` без `VidInit()`.
- Превью стековых элементов (`StatusIcons`, `AmmoHistory`, `TeamBar`, `WeaponMenu`, `SayText`)
  показывает представительный случай: реальная высота зависит от числа активных записей.
- Очень маленький scale (например 0.1) может дать артефакты из-за целочисленного округления.

## Связанные cvar'ы
- `hud_layout_reload` — set to 1 для перечитывания `scripts/HudLayout.txt` в рантайме.
