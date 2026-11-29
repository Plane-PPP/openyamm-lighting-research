# J12. Световой стенд пролога Arx Fatalis

Два прохода на одной геометрии. Слева в сравнении текстура, умноженная на запечённый цвет вершин Arx. Справа та же геометрия в OpenYAMM с лампами из LLF. В каждой серии восемь поз, 1280×960, вертикальный FOV 60°. Стенд использует английскую копию Arx Fatalis 1.22 из GOG.

- Лист сравнения — `<local>/projects/openyamm-mapstudio/output/maps/arx_lab/comparison.jpg`.
- Лист Arx — `<local>/projects/openyamm-mapstudio/output/maps/arx_lab/arx-sheet.jpg`.
- Полноразмерные кадры — `<local>/projects/openyamm-mapstudio/output/maps/arx_lab/arx/` и `<local>/projects/openyamm-mapstudio/output/maps/arx_lab/openyamm/`.
- Сцена Blender, GLB и метаданные indoor-компилятора — `<local>/projects/openyamm-mapstudio/output/maps/arx_lab/work/arx_lab.blend`, `<local>/projects/openyamm-mapstudio/output/maps/arx_lab/work/arx_lab.glb` и `<local>/projects/openyamm-mapstudio/output/maps/arx_lab/work/arx_lab.geometry.yml`.
- Частный mount — `<local>/projects/openyamm-mapstudio/output/maps/arx_lab/mount/`. В нём карта `worlds/mm7/maps/arx_lab.blv`, её `arx_lab.scene.yml` и текстуры `worlds/mm7/textures/arx*.oytex`.

Игровые ресурсы и результаты находятся в `ArxFatalis-Materials/game/` и `<local>/projects/openyamm-mapstudio/output/maps/arx_lab/`. Скрипты, патч, конфигурация камер и этот отчёт лежат в репозитории.

## Шаг 0. Данные и старт

`innoextract` извлёк два архива и свободно лежащие текстуры из установщика. В полном списке также есть `sfx.pak`, `speech.pak` и `loc.pak` с запасными именами для речи и локализации. Для стенда извлечены только `data.pak`, `data2.pak` и `graph/`. В `game/installer-list.log` лежит список установщика. В `game/pak-inventory.json` перечислены оба архива из следующей таблицы. Здесь `game/` в путях **внутри PAK** входит в имя ресурса.

| Архив | Записей | Уровни и текстуры |
|---|---:|---|
| `data.pak` | 5 590 | 23 LLF в `graph/levels/level*/`, 23 FTS в `game/graph/levels/level*/fast.fts`, 2 466 файлов в `graph/obj3d/textures/` |
| `data2.pak` | 3 523 | 23 DLF в `graph/levels/level*/` и 3 файла в `graph/obj3d/textures/` |
| Свободные файлы | | Установщик добавляет `graph/obj3d/textures/` с заменами. При совпадении пути берётся свободный файл. Расширения проверяются в порядке Libertatis. |

`DANAE_StartNewQuest()` вызывает `DanaeLoadLevel(AreaId(1))`. Движок берёт `pos_edit` и `angle_edit` из `level1.dlf`. Сдвиг `Mscenepos` из `fast.fts` прибавляется к позиции игрока и лампам. В этой копии `pos_edit = (−8072.833, −267.767, 3806.724)`, сдвиг `(16250, 3105.079, 5550)`, итоговый старт `(8177.167, 2837.313, 9356.724)` в координатах Arx. Углы DLF `(pitch 16.484°, yaw 191.145°, roll 0°)`. DLF содержит 0 собственных ламп, отдельный `level1.llf` даёт 524 лампы и 214 602 цвета углов. Core.cpp (`<local>/projects/Medusa-Vision-Docs/research/arx/src/ArxLibertatis-base/src/core/Core.cpp#L1145`) · LoadLevel.cpp (`<local>/projects/Medusa-Vision-Docs/research/arx/src/ArxLibertatis-base/src/scene/LoadLevel.cpp#L223`) · Mesh.cpp (`<local>/projects/Medusa-Vision-Docs/research/arx/src/ArxLibertatis-base/src/graphics/data/Mesh.cpp#L620`)

## Шаг 1. Срез и контроль LLF

Граница идёт по комнатам FTS. Камера и соседние камеры занимают 26, 40 и 42, пост и коридоры — 41, 8 и 9. Из тюрьмы маршрут идёт через 43 в зал 14 и через 15 в каменную полость 3. В срез вошли помещения 6 и 7 над и под проёмами 4, 5 и 14, боковые карманы 17 и 39, а также соседние камеры 44, 27 и 45. Взяты целые комнаты, поэтому зигзагообразные стены и полы у проёмов сохранили форму. Ответвления к остальной карте заканчиваются на границе среза. Выбранные комнаты и камеры (`<local>/projects/Medusa-Vision-Docs/research/arx/lab/poses.yml`)

Фоновый импорт использует FTS и LLF-сериализаторы аддона Libertatis. Распаковывает PKWARE DCL его же `src/io/Blast.cpp` через небольшой C ABI. Патч аддона добавляет ветку для Blender 5.3 в `arx_io_material.py` из Arx Libertatis `5b95e4c5ca` (Arx Libertatis Team, GPLv3+). Цвета LLF прикладываются к углам до фильтрации граней. Треугольники исходного четырёхугольника идут по диагонали 1–2, как в Libertatis. Шейдер выводит RGB текстуры × RGB угла через Emission с преобразованием вида Raw. Лампы в `.blend` лежат в коллекции **LLF sources**, отключённой для рендера. Свойства объектов и `work/arx_lab.metadata.json` сохраняют позиции, RGB, fallstart, fallend, intensity и флаги. Мощность ламп Blender задана предварительно как `1000 × intensity` Вт, её нужно калибровать при реальном запекании. Патч аддона (`<local>/projects/Medusa-Vision-Docs/research/arx/lab/tools/blender-5.3.patch`)

Оба прохода используют 43 687 треугольников. Из одинакового входа убрано 5 скрытых или нетекстурированных полигонов, 563 полупрозрачных поверхности с устаревшими режимами смешивания (вода, паутина, накладки факелов) и 788 полигонов с запечёнными в FTS текстурами гоблинов. Ещё 34 треугольника вырождаются при округлении до целых координат BLV и убраны в обеих версиях. Для BMP чёрный ключ превращён в альфу. В частности, `alpha.bmp` целиком прозрачна. Открытия решёток и контуры подвесов используют те же маски в обоих проходах. Исходные интерактивные объекты, скрипты, NPC, предметы и квесты в сцену стенда не входят.

Координаты для Blender и BLV совпадают. Если `(x,y,z)` — абсолютное положение Arx, где `+y` направлено вниз, и `(x₀,y₀,z₀) = (8177.167, 3105.149, 9356.724)` — начало стенда на высоте пола, то результат равен `0.6 × (x−x₀, z−z₀, y₀−y)`. Высота глаз OpenYAMM 160 единиц соответствует 266,67 единицы Arx, почти как разность высоты старта DLF и пола. Точка входа партии на полу при `(8150, 3105.149, 9305)` Arx, рядом с исходной точкой. Камера 01 смещена внутрь камеры заключённого, чтобы обе версии смотрели мимо ближней геометрии, и сохраняет направление взгляда DLF. Остальные позы задают точку взгляда. Для тура из координаты глаза вычитается высота глаз партии по Z, движок прижимает ноги к полу. Округление BLV и привязка к полу иногда дают сдвиг контура на несколько пикселей. Координаты Arx (`<local>/projects/Medusa-Vision-Docs/research/arx/lab/poses.yml`) · Пересчёт (`<local>/projects/Medusa-Vision-Docs/research/arx/lab/tools/poses.py`)

## Шаг 2. BLV, текстуры и лампы

GLB экспортирован с вертикалью Z и масштабом 1 на стороне компилятора. Сборка штатным `oymap compile-indoor` дала 23 701 вершину, 43 733 грани, 17 секторов FTS и нулевой резервный сектор BLV. Все 23 внутренних портала перенесены как 46 треугольных граней. Метаданные связывают узлы `ROOM_XX` с id `room_XX`; OpenYAMM ожидает, что передняя комната находится с положительной стороны нормали. Первая сборка с перевёрнутым обходом порталов показывала чёрный проём в 02 и срезала свод в 07 и 08. С обходом оригинала эти области видны при включённом портальном отсечении. BSP и контуры автомапы для стенда отключены. Лимит BLV — 65 535 граней и целые int16 для координат и UV. Склейка плоских граней выключена, чтобы сохранить триангуляцию.

140 текстур получили идентификаторы `arxNNNN` под 10-байтное поле BLV. Размеры остались исходными, UV переведены в тексели с фактической шириной и высотой. Копии PNG с альфой приготовлены готовым `openyamm_model_texture_cook` как BC7 с полной цепочкой mip в x1 `worlds/mm7/textures/`. `map_stats.txt` в частном mount добавляет одну запись к таблице стандартных активов для разрешения `arx_lab.blv` в мире `mm7`. Окружение и пустое начальное состояние заданы в `arx_lab.scene.yml`. Сборка OpenYAMM и студии не потребовалась.

| Поле LLF | Перевод в OpenYAMM |
|---|---|
| `pos` | Прибавить `Mscenepos` и применить тот же пересчёт, что к геометрии. Сохраняются лампы, исходная сфера которых пересекает твёрдую геометрию среза. |
| RGB | Ограничить каналы диапазоном 0–1, умножить на 255 и округлить. |
| `fallend` | Радиус `0.6 × fallend` в обеих границах `radius` записи `pulsing_lights`. |
| `fallstart` | Сохранить значение в сцене Blender и JSON. В OpenYAMM радиальная кривая затухает плавно от центра. Плато Arx до `fallstart` эта схема не выражает. |
| `intensity` | Верхняя яркость `0.35 × intensity`. 0,35 — выбранный общий коэффициент первой пробы, без подгонки по отдельным лампам. Для 247 постоянных источников обе границы интенсивности равны. Используется `pulsing_lights` с постоянной кривой, потому что runtime собирает статические BLV-источники с `intensity = 1` независимо от поля `brightness`. |
| `EXTRAS_SEMIDYNAMIC`, `ex_flicker` | 38 источников получают синус 4 Гц с фазой по ID. Нижняя граница равна верхней × `(1 − 0.5 × max(ex_flicker))` при ограничении каналов 0–1. Это приближение случайной поканальной модуляции Arx. |
| `EXTRAS_STARTEXTINGUISHED` | `start_on: false` для 5 из 38 источников. |
| Остальные флаги | Сохранены в JSON и Blender. Пламя, дым и ореол отсутствуют в проходе света. |

В игре выключены HUD, грейдинг, AO, тени, lightmaps, bloom, mist и рельефные материалы. Факел партии не активирован. Тур держит игровую симуляцию, а фазу синуса считает по времени рендера. Поэтому повтор тура может менять отдельное пятно у огня.

## Повтор

Из корня `Medusa-Vision-Docs`:

```bash
lab=<local>/projects/openyamm-mapstudio/output/maps/arx_lab
python=<local>/.local/share/openyamm-toolchain/python-venv/bin/python
export PYTHONDONTWRITEBYTECODE=1

research/arx/lab/tools/extract.sh
python3 research/arx/lab/tools/survey.py
research/arx/lab/tools/blender.sh > "$lab/work/blender.log" 2>&1
"$python" research/arx/lab/tools/sheets.py
research/arx/lab/tools/build.sh > "$lab/work/build.log" 2>&1
research/arx/lab/tools/capture.sh > "$lab/work/capture.log" 2>&1
"$python" research/arx/lab/tools/sheets.py --compare
```

Обёртка `heavy.sh` ждёт занятый слот и передаёт `TMPDIR` и путь к кэшу непосредственно в защищённый процесс. Первый неудачный запуск `run_game.sh --isolated` создал рабочий каталог в `/tmp`, поскольку переменная окружения не передалась через `safe-heavy-run`. Каталог перенесён в `arx_lab/tmp/`; последующие запуски создают его там сразу. Если менять только камеры, достаточно `blender.sh --render-only`, `stage.py` под указанным Python, `capture.sh` и двух вызовов `sheets.py`. `capture.log` показывает путь к `game.log` и `run.json`. Съёмка проходит под Xvfb через `tools/run_game.sh --isolated` с частным `--extra-mount`.

## Что видно на листе

- **01–02.** Камера заключённого остаётся тёмной в обоих проходах. На 02 близкая кладка читается примерно одинаково, а лампа OpenYAMM выделяет дальнюю стену в арке. LLF ведёт взгляд по полу и оставляет дальний проём почти тёмным.
- **03–06.** Расстановка источников уже даёт тёплые ориентиры. На 05 сильное пятно охватывает левую стену, потолок и часть правой стены. На 06 кладка и пол у колонны освещены равномернее, чем в LLF, где глубина держится на тени вокруг колонны и отдельном тёплом проёме в дальней стене. На 05 медиана luma PNG меняется с 6 до 39, 90-й процентиль — с 12 до 92 по шкале 0–255. На 02 медианы около 17–18. Это оценки конкретных кадров, включая текстуры и их фильтрацию.
- **07–08.** Контуры свода, сталагмиты и верхние уступы совпадают по положению. LLF оставляет уступы в тени и рисует широкие, мягкие области света. OpenYAMM даёт на стенах небольшие оранжевые пятна, а фон и дно пещеры светлее. Минимальный ambient в этой сборке OpenYAMM — 0,18, а запечённый слой Arx может опускаться ниже.

Сравнение показывает совместный эффект разных кривых затухания, фиксированного фона OpenYAMM, отсутствия геометрических теней у перенесённых точечных ламп и включённых полудинамических источников в правой колонке. Слева записан только слой LLF. Из этого листа нельзя отдельно оценить вклад мерцания. Сравнение (`<local>/projects/openyamm-mapstudio/output/maps/arx_lab/comparison.jpg`) · [Исходный слой Arx](../ARX_TECHNIQUES.md)

## Шаг 3. Три колонки на тех же позах

1. Зафиксировать серию **Arx LLF** как контроль. Оставить одинаковые камеры, PNG, 1280×960 и выключенные эффекты.
2. Для **ламп OpenYAMM** повторить тур с постоянной средней яркостью у 38 полудинамических записей. Это даст воспроизводимую фазу для сравнения. На 02, 05 и 06 отдельно измерить фон и пятно у источника. Проверить, сохраняется ли тёмный промежуток, если подогнать общий gain по освещённой стене.
3. Для **Cycles** взять тот же BLV и штатный `<local>/projects/openyamm-mapstudio/tools/lighting/bake_indoor.py`. Подготовить частное дерево активов для `--assets` и цветные PNG для `--sources`. Передать постоянные источники через `--extra-lights` с пересчитанными позициями, радиусами и энергией. Запечь прямой свет, тени и отскок в `arx_lab`, затем проверить загрузку `arx_lab.lighting` с хешем этого BLV. Убрать постоянные источники из runtime-варианта с bake. Динамические оставить либо с одинаковой зафиксированной яркостью в обеих колонках OpenYAMM, либо выключенными в обеих. На 05 сравнить длину пятна за углом, на 06 тень от колонны, на 07 и 08 читаемость дальних уступов. В Medusa переносить наблюдения о расстановке и затухании света на собственных материалах.

STATUS: done

## J13. Уровень Enhanced

Стенд сохраняет геометрию и восемь поз J12. A и B взяты из исходных серий J12. C использует закреплённые лампы и материалы OpenYAMM, C2 добавляет к материалам запечённый LLF, D использует bake Cycles и те же материалы в OpenYAMM. E оставлена под снимки Windows. Инструкция для автора (`<local>/projects/Medusa-Vision-Docs/research/arx/lab/ENHANCED_SHOTS.md`)

### Карты 140 текстур

На исходном размере каждой цветной текстуры рассчитывается яркость BT.709. Для RG берётся Sobel 3×3 с зажатыми краями, крайний ряд и колонка имеют плоскую нормаль. Направление уклона переведено в касательные компоненты нормали OpenYAMM с осью +Y вверх по изображению. Масштаб уклона соответствует множителю Enhanced `6 × 0,5` после чтения его кодированных наклонов. Высота равна `clamp(0,5 + 2 × (mip_около_64 − mip_1×1), 0, 1)`. Грубое mip строится box-фильтром и читается билинейно. Шейдер Enhanced (`<local>/projects/Medusa-Vision-Docs/research/arx/src/ArxEnhanced-0.1.0/src/graphics/d3d11/D3D11Shaders.h#L1004`) · Подготовка карт (`<local>/projects/Medusa-Vision-Docs/research/arx/lab/tools/enhanced_materials.py`)

Имя проверяется целыми словами в порядке таблицы Enhanced. В OpenYAMM шероховатость принята равной `min(1, (2/(n+2))^0,25 / max(k,0,05)^0,20)`, где `n` — степень, а `k` — сила блика Blinn–Phong. Первое слагаемое задаёт примерную ширину блика GGX, поправка на `k` расширяет слабые блики. Металличность берётся из поля `metallic` Enhanced. Диэлектрик OpenYAMM имеет фиксированное F0 0,04, поэтому даже класс с нулевым бликом Enhanced сохраняет слабый отклик. Таблица Enhanced (`<local>/projects/Medusa-Vision-Docs/research/arx/src/ArxEnhanced-0.1.0/src/graphics/d3d11/D3D11Texture.cpp#L33`) · GGX OpenYAMM (`<local>/projects/openyamm-mapstudio/game/shaders/surface_material.sh:246`)

| Слово в имени | Сила | Степень | Шероховатость | Металл | Текстур |
|---|---:|---:|---:|---:|---:|
| `lava`, `fabric`, `sand`, `soil`, `gravel`, `earth`, `dust`, `straw`, `plant`, `hair`, `fur`, `clothe` | 0 | 1 | 1,000 | 0 | 24 |
| `water` | 1 | 96 | 0,378 | 0 | 0 |
| `wet` | 0,8 | 64 | 0,436 | 0 | 0 |
| `blood` | 0,7 | 64 | 0,448 | 0,3 | 0 |
| `mud` | 0,5 | 48 | 0,514 | 0 | 0 |
| `quartz`, `crystal`, `diamond`, `gems`, `mirror` | 0,6 | 128 | 0,390 | 0 | 0 |
| `glass`, `vitrail` | 1 | 128 | 0,352 | 0 | 0 |
| `ice` | 0,3 | 96 | 0,481 | 0 | 14 |
| `marble` | 0,6 | 64 | 0,462 | 0 | 8 |
| `rust` | 0,3 | 16 | 0,735 | 1 | 0 |
| `metal`, `weapon`, `plate`, `sword` | 0,9 | 40 | 0,477 | 1 | 5 |
| `iron` | 0,8 | 32 | 0,515 | 1 | 1 |
| `gold`, `mithril`, `silver` | 1 | 48 | 0,447 | 1 | 0 |
| `chainmail` | 0,7 | 24 | 0,566 | 1 | 0 |
| `shield` | 0,6 | 32 | 0,545 | 1 | 0 |
| `stone` | 0,6 | 48 | 0,495 | 0 | 73 |
| `rock` | 0,5 | 40 | 0,537 | 0 | 0 |
| `bone` | 0,4 | 32 | 0,592 | 0 | 0 |
| `flesh` | 0,2 | 16 | 0,797 | 0 | 2 |
| `wood`, `woodl` | 0,15 | 10 | 0,934 | 0 | 2 |
| без совпадения | 0,3 | 32 | 0,627 | 0 | 11 |

BC7 и полную цепочку mip готовит штатный `openyamm_model_texture_cook` с режимом данных, который вызывает `tools/surface_materials.py`. У `_n` RG — нормаль, B — 0. У `_d` R — нейтральная окклюзия 1, G — шероховатость, B — металл, A — высота. Настольный mount выбирает `textures_x4` и `surface_materials_x4`. Цвет увеличен вчетверо билинейно с сохранением логических UV, карты увеличены с исходного размера вдвое, как требует отношение размеров 1:2. Проверка x1 с тем же факелом выявила побайтово равный RGB при on/off материалов. Загрузчик сверяет источники соседних папок, а overlay монтирует парную папку материалов для выбранного ненативного tier. Штатный cook (`<local>/projects/openyamm-mapstudio/tools/surface_materials.py:354`) · Проверка размеров (`<local>/projects/openyamm-mapstudio/game/maps/MapAssetLoader.cpp:1835`) · Mount папок (`<local>/projects/openyamm-mapstudio/engine/AssetFileSystem.cpp:929`)

### Лампы, C2 и Cycles

C берёт позиции, RGB, радиусы и состояния источников из J12. Для полудинамических ламп использовано среднее двух границ J12 и частота 0. Пять из 38 записей сохраняют `start_on: false`. Обычные лампы BLV остались выключены, постоянные источники C заданы через `pulsing_lights`, и шейдер получает их направления. Общий gain C — 0,04 против 0,35 в J12. Все 17 комнат оставлены на уровне темноты 31. Данные комнаты и скриптовая установка уровня темноты проходят через одну функцию с ограничением 0,18. Путь запечённых поверхностей читает RGBM напрямую. Значения световой карты ниже 0,18 работают без изменений движка. Темнота сектора (`<local>/projects/openyamm-mapstudio/game/indoor/IndoorLightingRuntime.cpp:746`) · Чтение RGBM (`<local>/projects/openyamm-mapstudio/game/shaders/fs_indoor_textured_lit.sc:94`)

Для C2 у каждого BLV-треугольника зафиксированы три цвета LLF. Ключ сопоставления состоит из комнаты, текстуры и точек с округлением float32 по правилам BLV. Совпали все 43 687 поверхностей, 88 повторяющихся ключей имеют те же цвета. 46 портальных треугольников оставлены без записей. Пять страниц RGBM 1024×1024 кодируют барицентрические градиенты с полями вокруг каждого треугольника. RGBM и BC7 вносят квантование, а C2 также включает обработку материала и постэффекты. C2 держит 33 активных полудинамических записи при gain 0,08. Постоянный свет находится в LLF, статических ламп для отдельного блика поверх LLF в OpenYAMM нет. Перенос LLF (`<local>/projects/Medusa-Vision-Docs/research/arx/lab/tools/enhanced_llf.py`) · Формат lightmap (`<local>/projects/openyamm-mapstudio/devdocs/INDOOR_BAKED_LIGHTING.md`)

D использует `bake_indoor.py` и `--extra-lights` с 247 постоянными источниками при gain 0,08. Blender 5.3.0, 12 сэмплов, до двух диффузных отскоков, шаг 24 единицы, радиус источника 12. Профиль задаёт фоновый множитель 0,14, что даёт полку 0,0252 в световой карте. Bake рассчитан в том же BLV с его окклюзией и средним цветом текстур для отскока. В кадре OpenYAMM читает две страницы Cycles, применяет карты материала и те же полудинамические источники, что в C2. Блик и параллакс вычисляет OpenYAMM, а прямой диффузный свет, геометрические тени и отскок — Cycles. Входной baker использует средний альбедо материала и приближение прозрачности, поэтому мелкие тени вырезов и окраска отдельных текселей в bounce упрощены. Профиль (`<local>/projects/Medusa-Vision-Docs/research/arx/lab/cycles_profile.yml`) · Вызов bake (`<local>/projects/Medusa-Vision-Docs/research/arx/lab/tools/enhanced_cycles.sh`)

### Повтор

В частном mount включены `surface_materials`, `surface_parallax`, `surface_reflections`, тени, AO, bloom и грейдинг. Резкость 50. На этом сервере захват использует 1280×960, `antialiasing=off` и `bmodel_filtering=linear`. При 4× MSAA и анизотропном фильтре кадр с материалами на llvmpipe занимал 17–22 с и превышал трёхсекундный тайм-аут штатного захвата. J12 A и B оставлены в исходном виде. После подготовки J12 выполнить из корня репозитория:

```bash
lab=<local>/projects/openyamm-mapstudio/output/maps/arx_lab/j13
python=<local>/.local/share/openyamm-toolchain/python-venv/bin/python
export PYTHONDONTWRITEBYTECODE=1
mkdir -p "$lab"
research/arx/lab/tools/enhanced_materials.sh > "$lab/materials-x4.log" 2>&1
"$python" research/arx/lab/tools/enhanced_stage.py --calibration
research/arx/lab/tools/enhanced_cycles.sh > "$lab/cycles-final.log" 2>&1
research/arx/lab/tools/enhanced_llf.sh > "$lab/llf-transfer.log" 2>&1
for series in torch torch-control gain-00 gain-04 gain-08 C C2 D effects; do
  research/arx/lab/tools/enhanced_capture.sh "$series" > "$lab/$series-final.log" 2>&1
done
"$python" research/arx/lab/tools/enhanced_measure.py
"$python" research/arx/lab/tools/enhanced_sheets.py
```

### Листы

- Восемь поз, пять колонок — `<local>/projects/openyamm-mapstudio/output/maps/arx_lab/j13/comparison-j13.jpg`.
- Кладка у факела, пол и свод пещеры, вырезки 320×240 без масштабирования — `<local>/projects/openyamm-mapstudio/output/maps/arx_lab/j13/closeups-j13.png`.
- Проверка карт факелом партии, четыре вырезки 1:1 — `<local>/projects/openyamm-mapstudio/output/maps/arx_lab/j13/torch-check-j13.png`.
- Полные кадры — `<local>/projects/openyamm-mapstudio/output/maps/arx_lab/j13/{C,C2,D,torch,torch-control}/`. Данные переноса LLF и замеры — `<local>/projects/openyamm-mapstudio/output/maps/arx_lab/j13/{llf-transfer,luma-j13}.json`. Отчёт bake — `<local>/projects/openyamm-mapstudio/output/maps/arx_lab/j13/cycles/report.json`.

### Яркость при одном gain

В измерении `enhanced_measure.py` используется среднее BT.709 в прямоугольниках одинаковых PNG 1280×960, шкала 0–255. В каждой ячейке сначала стена, затем тёмный промежуток. На 06 стена — грань ближней колонны. Этот экранный замер включает исходный цвет, материал и постобработку.

| Поза | A · LLF | B · J12 | C · gain 0 | C · gain 0,04 | C · gain 0,08 | C2 | D |
|---|---:|---:|---:|---:|---:|---:|---:|
| 02 | 44,9 / 5,4 | 29,3 / 27,8 | 16,6 / 12,0 | 20,1 / 15,6 | 23,1 / 18,6 | 50,4 / 12,9 | 4,9 / 9,4 |
| 05 | 10,1 / 12,5 | 86,2 / 69,6 | 16,7 / 18,1 | 29,1 / 26,1 | 38,4 / 33,3 | 32,8 / 28,6 | 26,6 / 18,0 |
| 06 | 21,0 / 8,8 | 25,2 / 62,5 | 13,9 / 13,6 | 18,0 / 21,3 | 21,2 / 27,8 | 23,8 / 24,4 | 4,5 / 18,4 |

Среднее по трём участкам стен в C при 0,04 — 22,4 против 25,3 в LLF. По отдельности яркость расходится, особенно у стены 02 и факела 05. Снижение gain гасит лишний свет 05 и 06 вместе с нужным светом 02. При выключенных лампах фон C уже выше LLF во всех трёх тёмных областях. C2 восстанавливает контраст стены и дверного проёма на 02, рисунок запечённого света на 07–08 и тёплый дальний проём 06. Полудинамика и блик всё ещё заполняют часть тени на 05 и 06. У D хорошо видны перекрытие света за поворотом 05 и затенённая грань колонны 06, а окружающая кладка 02 и дальний свод 07–08 слишком тёмные при этой экспозиции.

### Техника Enhanced → что дал OpenYAMM на стенде → чего не хватает и почему

| Техника Enhanced | Что дал OpenYAMM на стенде | Чего не хватает и почему |
|---|---|---|
| Рельеф | На 05 и в контроле с факелом контур камней и микрорельеф реагируют на направление света. Свет без карт оставляет главным образом цветовой рисунок оригинальной текстуры. | Sobel принимает нарисованные тени и пятна за высоту. На 05 часть сухой кладки выглядит как оплавленная или мокрая поверхность. OpenYAMM требует отдельные приготовленные карты. |
| Блик от статических ламп | Лампы J12, заведённые через `pulsing_lights`, дают движущийся с ракурсом блик в C. В C2 и D сверкают те же полудинамические пятна на потолке 04–06 и на полу 06. | RGBM хранит цвет без направления. Native BLV и bake Cycles не дают отдельного статического блика. Динамический список OpenYAMM добавляет диффузный свет вместе с GGX, тогда как Enhanced умеет выбирать до 24 статических ламп для одного блика поверх LLF. |
| Параллакс | 05 показывает смещение фактуры в швах. OpenYAMM идёт десятью шагами по высоте, ослабляет эффект с углом и дистанцией. | Силуэт задаёт исходная геометрия. На близкой кладке есть тяжёлые сдвиги из-за диапазона глубины 8 единиц карты. У Enhanced свои масштаб и уточнение пересечения. |
| Отражения | На гладких гранях работает среда комнаты и SSR по цвету и позиции предыдущего кадра. Металл и часть камня подходят по порогу шероховатости. | Дальний, закрытый и выходящий за экран источник выпадает из трассировки. В срезе J12 отсутствует полупрозрачная вода, а профиль roughness из имён не воспроизводит специальные маски льда, зеркала и воды Enhanced. |
| AO | Экранное AO затемняет контакт пола с колонной 06 и углы. В материалах канал AO оставлен нейтральным. | Экранное AO не знает скрытую геометрию и не исправляет избыток комнатного ambient по всему проходу. |
| Bloom | Включён режим для эмиссионных моделей и аддитивных эффектов. Пульсирующая лампа сцены даёт освещение поверхности. | В этом срезе нет эмиссионного пламени, которое рисуется в glow view. Яркий GGX-блик на потолке сам по себе не запускает bloom OpenYAMM. У Enhanced порог применяется к цвету кадра. |
| Грейдинг | Настольный cinematic grading и резкость 50 применены к C, C2 и D. Переход к более нейтральной кладке виден рядом с тёплым J12 B. | OpenYAMM и Enhanced используют разные кривые и пресеты. Цвет сравнивается с контролем при разных постэффектах. |
| Мерцание | `pulsing_lights` задаёт частоту и амплитуду. В J13 фаза исключена из замера через одинаковые границы яркости и нулевую частоту. | Обычная кривая OpenYAMM меняет общую интенсивность, Enhanced наследует случайную поканальную модуляцию Arx. |
| Ореолы | Блик на материале виден непосредственно в кадре. Ореол источника потребовал бы светящейся модели, аддитивного эффекта или отдельного билборда. | Срез J12 исключил полупрозрачные накладки и эффекты факелов. Перенос записи LLF сам по себе не рисует пламя, ореол или дым. |
| Сглаживание моделей | Стенд показывает исходные силуэты BLV, карты рельефа изменяют ответ на свет внутри грани. | В срезе нет персонажей для прямого теста. У OpenYAMM отсутствует соответствующий Enhanced путь PN-тесселяции; сглаженный силуэт задаётся геометрией модели и LOD. |

### Три вывода для Medusa

1. Композицию постоянного света и провалы между зонами лучше задавать световой картой. Серии 02 и 07 показывают, что положение пятен и тёмных уступов переживает смену движка, пока сохраняется запечённый цвет.
2. Нормаль и высоту стоит разводить по частотам и ослаблять на сухой кладке. Близкая стена 05 показывает, как Sobel из альбедо и глубокий параллакс превращают обычный камень в мокрый. Подвижный ближний свет имеет смысл оставлять для выбранных материалов с явной шероховатостью.
3. Отражение материала, блик, пламя и его ореол требуют разных данных. На стенде один точечный источник убедительно подсвечивает рельеф, но белое пятно на потолке остаётся без видимого огня. В городе для ключевых фонарей нужны согласованные положение, эмиссионный объект и свет на соседней кладке.

На первых запусках Blender успел создать три файла `.pyc` в `<local>/projects/openyamm-mapstudio/tools/lighting/__pycache__/`. В обеих обёртках запись Python bytecode отключена. Claude удалил эти три файла 28.11.

STATUS: partial — J13 остановлен недельным предохранителем (85%) в 06:19 UTC после листов, замеров, README и ENHANCED_SHOTS.md; запись в журнал дописал Claude.

## J15. GPU

### 1. Виртуальный экран RTX 5060

В VM RTX 5060 видна как `01:00.0` (`10de:2d05`), аудиофункция — `01:00.1`, загружен открытый модуль NVIDIA 595.99.02. В процессе Codex каталог `/dev` перекрыт отдельным tmpfs без `/dev/nvidia0`, `/dev/nvidiactl`, `/dev/dri` и `/dev/tty0`. Здесь `nvidia-smi` не связывается с драйвером, Vulkan перечисляет только llvmpipe, а `eglinfo -B` завершается с кодом 139. `safe-heavy-run` останавливается на подключении к пользовательскому systemd с `No data available`, в том числе с явными `XDG_RUNTIME_DIR` и `DBUS_SESSION_BUS_ADDRESS`. Диагностика сохранена в `<local>/projects/openyamm-mapstudio/output/maps/arx_lab/gpu/diagnostics-j15.log`.

Подготовлен дисплей `:99` (`<local>/projects/Medusa-Vision-Docs/research/arx/lab/tools/gpu_display.sh`) с Xauthority, привязкой к `PCI:1:0:0`, виртуальным экраном 2560×1440 и проверкой `glxinfo -B` по имени RTX 5060. Проверку виртуального экрана нужно повторить из обычной сессии `plane` в гостевой VM, где доступны устройства и `safe-heavy-run check`.

### 2. Libertatis 1.3-dev и данные

Скрипт сборки (`<local>/projects/Medusa-Vision-Docs/research/arx/lab/tools/libertatis_build.sh`) использует исходный срез `ArxLibertatis-base` (версия в `VERSION` — 1.3-dev), системные SDL2, Epoxy и OpenAL, Ninja, два задания и отдельный каталог `<local>/projects/Medusa-Vision-Docs/ArxFatalis-Materials/build-al/`. Нужные dev-пакеты установлены. Прогоны `build` и `data` через `safe-heavy-run` остановились до старта CMake и innoextract. Логи — `build-j15.log` и `data-j15.log` в `build-al/`.

Резервный snapshot `1.3-dev-2023-06-24` распакован в `build-al/`, исполняемый файл возвращает справку по `--help`. Команда `data` извлекает из GOG недостающие английские PAK и шрифт в `build-al/game/`. Захват передаёт отдельные `--data-dir` для этой папки, для исходного `ArxFatalis-Materials/game/` и для ресурсов Libertatis. Пакеты DEB и обёртка J14 пригодятся до подтверждения нативной сборки, поэтому сохранены.

### 3. Восемь поз в чистом Libertatis

Захват Libertatis (`<local>/projects/Medusa-Vision-Docs/research/arx/lab/tools/libertatis_capture.sh`) читает восемь блоков из ENHANCED_SHOTS.md (`<local>/projects/Medusa-Vision-Docs/research/arx/lab/ENHANCED_SHOTS.md`). Он вводит команды через `xdotool`, проверяет их по логу консоли, закрывает её и использует штатный F10. На запуске проверяет запись RTX 5060 в логе игры. Размер окна и каждого BMP сверяется с 1280×960. Для воспроизводимого старта можно указать `ARX_J15_SAVE` с сохранением уровня 1 после вступления внутри `ArxFatalis-Materials/`.

Прогон остановился на подключении `safe-heavy-run` к systemd. Путь для кадров — `<local>/projects/openyamm-mapstudio/output/maps/arx_lab/libertatis/`. Лист `<local>/projects/openyamm-mapstudio/output/maps/arx_lab/libertatis/sheet-libertatis.jpg` будет собран из A (LLF J12), восьми кадров Libertatis и C (J13 C2, LLF + эффекты). Средняя колонка ещё отсутствует, поэтому пламя, ореолы, частицы и туман по новому листу пока оценить нельзя.

На просмотренном листе `<local>/projects/openyamm-mapstudio/output/maps/arx_lab/j13/comparison-j13.jpg` две доступные колонки A и C2 сохраняют тёмный провал за аркой 02 и пятна на дальних уступах 07–08. В C2 на 04 и 06 видны светлые блики на потолке, на 05 рельеф ближайшей кладки сильнее, а у настенного держателя пламя не видно. Это сравнение Blender LLF с OpenYAMM J13. Для вывода об эффектах самого Libertatis нужна средняя колонка J15.

### 4. OpenYAMM на GPU и время кадра

Тур OpenYAMM (`<local>/projects/Medusa-Vision-Docs/research/arx/lab/tools/openyamm_gpu.sh`) использует исходную карту серии C, восемь поз J13, настольный профиль текстур x4, MSAA 4× и анизотропию 8×, тени, AO, bloom, грейдинг, параллакс, отражения и резкость 50. В этом проходе запрошены также mist и mist wisps. Для столбца сравнения с запечённым светом предусмотрен вариант C2. Все новые запуски и кадры идут в `<local>/projects/openyamm-mapstudio/output/maps/arx_lab/gpu/openyamm/`. Скрипт проверяет Nvidia GLX, OpenGL движка, фактический drawable, VSync off и восемь файлов.

OpenYAMM держит каждую позу 13 с. Сводка (`<local>/projects/Medusa-Vision-Docs/research/arx/lab/tools/j15_timings.py`) исключает первые две секундные записи каждой позы и берёт медиану FPS и соответствующий интервал 1000/FPS. При наличии валидных таймеров записывается также медиана секундных GPU p50. Libertatis отключает VSync и лимит FPS, пишет отдельный 10-секундный CSV MangoHud на позу. В его сводке используются среднее время отображённого кадра, FPS из среднего, p50 и p95. [Параметры логирования MangoHud](https://github.com/flightlessmango/MangoHud#hud-configuration)

Запуск серии C и все четыре замера остановились до запуска игр на той же ошибке systemd. Прочерки означают отсутствие измерений. Единицы каждой ячейки — FPS / мс кадра.

| Поза | OpenYAMM 1080p | OpenYAMM 1440p | Libertatis 1080p | Libertatis 1440p |
|---|---:|---:|---:|---:|
| 01 Стартовая камера | — | — | — | — |
| 02 Тюремный коридор | — | — | — | — |
| 03 Пост у камер | — | — | — | — |
| 04 Зал гоблинов у тюрьмы | — | — | — | — |
| 05 Выход тюрьмы в скалу | — | — | — | — |
| 06 Зал гоблинов у пещеры | — | — | — | — |
| 07 Вход в пещеру | — | — | — | — |
| 08 Нижний зал пещеры | — | — | — | — |

Проверены синтаксис оболочек, порядок восьми блоков камеры, сборка пробного листа из существующих изображений, обработка тестовых логов обоих движков и отказ при строке llvmpipe. Проверка реального ввода команд, захвата и статистики требует запуска игр в VM.

### 5. Патч Felldude, Nexus и Enhanced

Прямая ссылка патча `textures_path.zip` проверена диапазоном из одного байта. Google Drive ответил HTTP 206 с `Content-Range: bytes 188743680-188743680/352198611`. Возобновление J14 и последующая проверка CRC через `unzip -tq` не стартовали из-за `safe-heavy-run`. Сохранены `community/patch-parts/`, `textures_path.assembling` (188 743 680 Б) и `textures_path.zip.part` (2 622 514 Б). Архив `Arx_Neuralis_0.9.zip.part` по решению автора оставлен на 1 072 611 274 Б. [Патч автора Enhanced](https://drive.google.com/file/d/148-bFKTA1Q2CO1H18uJXvEctiywh0XAv/view)

Для Felldude нужен вход на Nexus. В моде **Arx Fatalis HD Textures 2026** выбрать **Files → Main files → ArxHDTexture2026 v1 → Manual Download**, 436,6 MB по карточке J14. Точный `file_id=79`. В Ubuntu можно установить Steam, а в нём выбрать Proton для EXE Enhanced. Proton поставляет согласованный комплект Wine, DXVK, vkd3d-proton и DXVK-NVAPI. Для 32-битного клиента Steam нужны также согласованные с 595.99.02 библиотеки NVIDIA i386 из того же источника, что драйвер. [Файл Nexus](https://www.nexusmods.com/arxfatalis/mods/25?tab=files&file_id=79) · [Релиз Enhanced](https://github.com/cmpayc/ArxLibertatisVR/releases/tag/enhanced-v0.1.0) · [Комплект Proton](https://github.com/ValveSoftware/Proton)

Команда для автора, пакеты в J15 не устанавливались.

```bash
sudo dpkg --add-architecture i386 && sudo apt update && sudo apt install steam-installer libvulkan1 libvulkan1:i386 mangohud
```

### Повтор из обычной сессии VM

Открой shell от `plane` в гостевой Ubuntu. Убедись, что `nvidia-smi` показывает RTX 5060, доступны `/dev/nvidia0` и `/dev/nvidiactl`, а `safe-heavy-run check` проходит. В текущей сессии пробный запуск Xorg завершился с `no screens found`. Лог в `<local>/projects/openyamm-mapstudio/output/maps/arx_lab/gpu/xorg-99/rootless-probe.log`.

```bash
cd <local>/projects/Medusa-Vision-Docs
tools=research/arx/lab/tools
conf="$("$tools/gpu_display.sh" prepare)"
sudo install -m 0644 "$conf" /etc/X11/arx-j15-nvidia.conf
"$tools/gpu_display.sh" start
```

Если запуск от `plane` в обычной сессии упирается в права на VT, в отдельном терминале запусти только выделенный сервер `:99` от root. Команда вызывает Xorg напрямую, поэтому менять общие правила `Xwrapper.config` не требуется. Для остановки сервера из этой команды используется Ctrl+C в его терминале. Сервер, запущенный от `plane` через `start`, останавливается через `gpu_display.sh stop`. [Параметры монитора NVIDIA](https://download.nvidia.com/XFree86/Linux-x86_64/555.58/README/xconfigoptions.html)

```bash
lab=<local>/projects/openyamm-mapstudio/output/maps/arx_lab
sudo /usr/lib/xorg/Xorg :99 -config /etc/X11/arx-j15-nvidia.conf \
  -auth "$lab/gpu/xorg-99/Xauthority" -nolisten tcp -noreset -novtswitch -sharevts \
  -logfile "$lab/gpu/xorg-99/Xorg.root.log"
```

После запуска продолжи из первого терминала. Сборку можно заменить командой `snapshot`, если CMake или компилятор вернёт ошибку. Для измерений по возможности передай один и тот же поствступительный `ARX_J15_SAVE` всем трём прогонам Libertatis.

```bash
"$tools/gpu_display.sh" env -- glxinfo -B
"$tools/libertatis_build.sh" build
"$tools/libertatis_build.sh" data
"$tools/libertatis_capture.sh" capture
"$tools/openyamm_gpu.sh" capture
for size in 1920x1080 2560x1440; do
    "$tools/openyamm_gpu.sh" bench "$size"
    "$tools/libertatis_capture.sh" bench "$size"
done
```

Для возобновления патча, если Google Drive продолжает отдавать запрошенные диапазоны:

```bash
safe-heavy-run run --profile build --jobs 1 --label j15-felldude-patch -- bash -euc '
    python3 -B ArxFatalis-Materials/build/j14-patch.py
    unzip -tq ArxFatalis-Materials/community/textures_path.zip
'
```

STATUS: partial — GPU-рендер, сборка из исходников, восемь кадров Libertatis и лист, серия C, замеры 1080p/1440p и докачка патча остановлены ограничениями текущей сессии

## J16. RTX 5060

### Сборка, данные и профили

Libertatis 1.3-dev собран из рабочего экземпляра upstream `5b95e4c5ca` в `ArxFatalis-Materials/build-al/source/`. Бинарник находится в `<local>/projects/Medusa-Vision-Docs/ArxFatalis-Materials/build-al/arx`. Правки движка применены к рабочей копии. Патч GPLv3+ (`<local>/projects/Medusa-Vision-Docs/research/arx/lab/tools/libertatis-j16.patch`) добавляет `--lab-tour FILE` для захвата без оконного ввода. Тур читает имя, XYZ глаза, yaw и pitch, время прогрева и измерения, путь снимка. Он грузит уровень 1, ставит камеру с вертикальным FOV 60°, переносит игрока на высоту пола стенда, скрывает интерфейс и завершает игру после последней позы. Источник координат для обеих серий Libertatis — позы J12 (`<local>/projects/Medusa-Vision-Docs/research/arx/lab/poses.yml`).

Из GOG извлечены английские PAK речи и локализации, звуковой PAK и шрифт. Профили L0 и L1 используют одни и те же данные. В `ArxFatalis-Materials/build-al/j16-user/L1/graph/` установлены 1 551 ресурс Felldude, поверх них 1 029 ресурсов патча, из которых 149 заменили совпадающие файлы. Пути приведены к нижнему регистру. Фактический ZIP патча содержит уже объединённое дерево `Graph`. Итого 2 431 файл ресурсов в пользовательском профиле L1. Манифест установки (`<local>/projects/Medusa-Vision-Docs/ArxFatalis-Materials/build-al/j16-user/L1/j16-textures.json`) · Порядок в COMMUNITY_BUILD (`<local>/projects/Medusa-Vision-Docs/research/arx/COMMUNITY_BUILD.md`) · [Релиз Enhanced](https://github.com/cmpayc/ArxLibertatisVR/releases/tag/enhanced-v0.1.0)

### GPU и повтор

- Libertatis использует `SDL_VIDEODRIVER=offscreen` и NVIDIA EGL. До сбоя пробная сборка записала `Using OpenGL 4.6.0 NVIDIA 595.99.02`, `Device: NVIDIA GeForce RTX 5060/PCIe/SSE2` и окно 1280×960. Проба остановилась на загрузке `misc/icons.ttf`. В командах тура указан каталог `source/data/core` с этим шрифтом, а проверка рендера уровня на сборке с туром упёрлась в состояние `GPU Reset Required`. Лог пробы (`<local>/projects/Medusa-Vision-Docs/ArxFatalis-Materials/build-al/probe-j16.log`) · Лог запуска L0 после сбоя (`<local>/projects/openyamm-mapstudio/output/maps/arx_lab/libertatis/L0/game.log`)
- Готовый OpenYAMM из `output/studio_game` требует оконный дескриптор для ненулевого drawable. Xvfb даёт окно и события. Частная обёртка EGL (`<local>/projects/Medusa-Vision-Docs/research/arx/lab/tools/j16_egl.c`) направляет рендер в NVIDIA surfaceless pbuffer запрошенного размера и пишет `GL_RENDERER` из текущего контекста в лог игры. Подтверждены `J16 OpenGL renderer: NVIDIA GeForce RTX 5060/PCIe/SSE2`, `GPU: vendor=0x10de`, 1280×960, VSync off и `4x MSAA, alpha to coverage on`. C2 использует `mount-llf` J13, настольные текстуры x4, 8× анизотропию, тени, AO, bloom, грейдинг, резкость 50, mist и mist wisps, материалы, параллакс и отражения. Лог игры (`<local>/projects/openyamm-mapstudio/output/maps/arx_lab/gpu/openyamm/C2-capture-1280x960/game.log`) · Профиль запуска (`<local>/projects/openyamm-mapstudio/output/maps/arx_lab/gpu/openyamm/C2-capture-1280x960/launch-settings.ini`)
- C2 сохранил три валидных кадра 01–03. Файл 04 воспроизводит 03 с расхождением только в полосе 8×1 пикселей у нижнего края и перенесён в `rejected/`. OpenYAMM завершился с SIGSEGV на позе 05. В журнале ядра во время тура зарегистрированы Xid 119 с тайм-аутом GSP RPC и Xid 154 с переходом в `GPU Reset Required`. После выхода процесса NVML показывает `GPU Recovery Action: Reset`, surfaceless EGL возвращает `eglInitialize failed`, L0 сообщает `Could not find a valid EGL device to initialize`. Для возобновления нужен сброс GPU администратором VM. Диагностика NVML и ядра (`<local>/projects/openyamm-mapstudio/output/maps/arx_lab/gpu/diagnostics-j16.log`) · Повторная проба EGL (`<local>/projects/openyamm-mapstudio/output/maps/arx_lab/gpu/egl-after-fault-j16.log`)

После восстановления GPU выполнить из корня `Medusa-Vision-Docs`. Данные, текстуры и сборка уже подготовлены. Если защищённый слот занят, повторить ту же команду через 20 с.

```bash
safe-heavy-run run --profile light -- nvidia-smi
safe-heavy-run run --profile light -- env \
    __EGL_VENDOR_LIBRARY_FILENAMES=/usr/share/glvnd/egl_vendor.d/10_nvidia.json \
    eglinfo -B -p surfaceless

tools=research/arx/lab/tools
safe-heavy-run run --profile build --jobs 2 --label j16-build -- "$tools/j16_gpu.sh" build
safe-heavy-run run --profile build --jobs 1 --label j16-data -- "$tools/j16_gpu.sh" data
safe-heavy-run run --profile build --jobs 1 --label j16-textures -- "$tools/j16_gpu.sh" textures

for series in L0 L1; do
    safe-heavy-run run --profile openyamm --label "j16-$series" -- \
        "$tools/j16_gpu.sh" libertatis "$series" capture 1280x960 || break
done
for size in 1920x1080 2560x1440; do
    safe-heavy-run run --profile openyamm --label "j16-L1-$size" -- \
        "$tools/j16_gpu.sh" libertatis L1 bench "$size" || break
done

safe-heavy-run run --profile openyamm --label j16-C2 -- "$tools/j16_gpu.sh" openyamm capture 1280x960
for size in 1920x1080 2560x1440; do
    safe-heavy-run run --profile openyamm --label "j16-C2-$size" -- \
        "$tools/j16_gpu.sh" openyamm bench "$size" || break
done

<local>/.local/share/openyamm-toolchain/python-venv/bin/python -B "$tools/j16_sheet.py"
```

### Листы и наблюдения

- Лист A / L0 / L1 / C2 с отметками отсутствующих кадров — `<local>/projects/openyamm-mapstudio/output/maps/arx_lab/libertatis/sheet-j16.jpg`.
- Крупные планы 1:1 — `<local>/projects/openyamm-mapstudio/output/maps/arx_lab/libertatis/sheet-j16-crops.png`. Это вырезки 352×280 пикселей без масштабирования. Кладка у факела (05) и пещерный свод (07) пока представлены в A. Для пола (03) доступны A и C2.
- Исходные A — `<local>/projects/openyamm-mapstudio/output/maps/arx_lab/arx/`. Кадры C2 01–03 — `<local>/projects/openyamm-mapstudio/output/maps/arx_lab/gpu/openyamm/C2-capture-1280x960/frames/`. Пути для Libertatis — `<local>/projects/openyamm-mapstudio/output/maps/arx_lab/libertatis/L0/` и `<local>/projects/openyamm-mapstudio/output/maps/arx_lab/libertatis/L1/`.

На просмотренном листе C2 высветляет тёмные участки 01–03. Медиана яркости PNG по шкале 0–255 в A и C2 соответственно составляет 6 и 8 для 01, 18 и 25 для 02, 8 и 14 для 03. Промежуток за аркой на 02 остаётся тёмным, но в C2 лучше читаются нижняя часть прохода и дальняя кладка. На крупном плане пола 03 в C2 виден более выраженный мелкий рельеф плит. В A крупные швы читаются по запечённому свету и рисунку текстуры, а светлые участки пола теплее. На потолке 03 в C2 заметны мягкие отсветы. В доступных трёх парах языки пламени, ореолы вокруг источника, взвесь и туман визуально не различимы. Для сравнения эффектов у факела, свода и резкости Felldude нужны оставшиеся GPU-кадры.

### FPS и время кадра

Единицы в таблице — FPS / мс. Четыре прогона в заданном разрешении ожидают восстановления GPU. Скрипт измерений (`<local>/projects/Medusa-Vision-Docs/research/arx/lab/tools/j16_runs.py`) в Libertatis считает кадры за 8 секунд после 2 секунд прогрева, исключая сохранение снимка. OpenYAMM держит позу 13 секунд. Скрипт пропускает первые две секундные записи, берёт медиану FPS и переводит её в мс через `1000 / FPS`. Результаты записываются в `timing.json` рядом с логами каждого прогона.

| Поза | C2 1920×1080 | C2 2560×1440 | L1 1920×1080 | L1 2560×1440 |
|---|---:|---:|---:|---:|
| 01 Стартовая камера | — | — | — | — |
| 02 Тюремный коридор | — | — | — | — |
| 03 Пост у камер | — | — | — | — |
| 04 Зал гоблинов у тюрьмы | — | — | — | — |
| 05 Выход тюрьмы в скалу | — | — | — | — |
| 06 Зал гоблинов у пещеры | — | — | — | — |
| 07 Вход в пещеру | — | — | — | — |
| 08 Нижний зал пещеры | — | — | — | — |

После съёмки L0, L1 и C2 следующий проход OpenYAMM использует Felldude с патчем как источник карт материалов J13. Сопоставить исходные имена текстур с `arxNNNN`, перепечь альбедо, normal, height и roughness по правилам J13, сохранив UV и маски прозрачности. Повторить те же камеры и LLF в отдельном mount. Генератор карт J13 (`<local>/projects/Medusa-Vision-Docs/research/arx/lab/tools/enhanced_materials.py`)

STATUS: partial — GPU требует сброса, не сняты L0, L1 и C2 04–08, листы неполные, замеров 1080p и 1440p нет

## J17. Libertatis без GPU

Для захвата используется SDL offscreen с Mesa EGL surfaceless и тур по восьми позам J12. Вертикальный FOV 60°, разрешение 1280×960, HUD скрыт. На первом листе были чёрные полосы от игрового скрипта стартовой сцены. Патч отключает полосы в режиме тура. После пересборки и повтора получены все 8 кадров L0 с исходными текстурами и все 8 кадров L1 с Felldude 2026 и патчем прозрачности. Нативные BMP движка преобразованы в PNG без потерь. FPS не измерялся.

Оба тура прошли все позы и завершились штатно. В логах Mesa llvmpipe (LLVM 20.1.2, 256 бит), ошибок движка и рендера нет. OpenAL сообщил о недоступном RTKit и продолжил работу с устройством `No Output`. Проверены размеры и уникальность кадров в каждой серии, для L1 подтверждена загрузка каталога замен `j16-user/L1/graph`. Лог L0 (`<local>/projects/openyamm-mapstudio/output/maps/arx_lab/libertatis/L0/game.log`) · Лог L1 (`<local>/projects/openyamm-mapstudio/output/maps/arx_lab/libertatis/L1/game.log`)

### Повтор захвата

Каждый вызов `safe-heavy-run` выполнить отдельной командой. Первая строка обновляет сборку после изменений патча. Режим `libertatis-cpu` выбирает программный OpenGL внутри скрипта и проверяет игровой лог.

```bash
safe-heavy-run run --profile build --jobs 2 --label j17-build -- <local>/projects/Medusa-Vision-Docs/research/arx/lab/tools/j16_gpu.sh build
safe-heavy-run run --profile openyamm --label j17-L0 -- <local>/projects/Medusa-Vision-Docs/research/arx/lab/tools/j16_gpu.sh libertatis-cpu L0 capture 1280x960
safe-heavy-run run --profile openyamm --label j17-L1 -- <local>/projects/Medusa-Vision-Docs/research/arx/lab/tools/j16_gpu.sh libertatis-cpu L1 capture 1280x960
<local>/.local/share/openyamm-toolchain/python-venv/bin/python -B <local>/projects/Medusa-Vision-Docs/research/arx/lab/tools/j16_sheet.py --j17
```

Если камера или запись кадра сорвётся после старта игры, посмотреть `game.log` проблемной серии. Обособленный запуск `libertatis-cpu "$series" capture 1280x960 --pose "$pose"` через тот же `safe-heavy-run` повторяет одну позу из poses.yml (`<local>/projects/Medusa-Vision-Docs/research/arx/lab/poses.yml`) и сохраняет лог `game-$pose.log`. Повторить пропущенные позы по одной и продолжить при отказе отдельной позы. Для листа с пропусками добавить `--partial`.

### Листы и наблюдения

- [Восемь поз, A | L0 | L1 | C2](../../images/sheet-j17.jpg).
- Кладка у факела, пол и свод, вырезки 352×280 пикселей в масштабе 1:1 (`<local>/projects/openyamm-mapstudio/output/maps/arx_lab/libertatis/sheet-j17-crops.png`).
- Кадры Libertatis лежат в `<local>/projects/openyamm-mapstudio/output/maps/arx_lab/libertatis/L0/` и `<local>/projects/openyamm-mapstudio/output/maps/arx_lab/libertatis/L1/`. A взята из `arx/` J12, C2 — из `j13/C2/`. В каждой колонке восемь кадров.

1. На 03–05 и 08 в обеих сериях Libertatis видно пламя. Крупный план 05 показывает белое ядро, тесный оранжевый ореол и отдельные светящиеся частицы выше факела. В A и C2 на 05 виден пустой держатель. В C2 главные светлые пятна 04–06 лежат на потолке, в Libertatis тёплый свет захватывает стену и пол рядом с источником.
2. Над факелом 05 видны полупрозрачные дымчатые завитки. На своде C2 в 07–08 есть мелкие светлые точки. Плотного слоя тумана в пещере на просмотренных кадрах не видно. По одиночным снимкам нельзя определить движение точек или вклад mist и wisps.
3. На кладке 05 L1 чётче показывает зерно камня, мелкие выбоины и края швов. В L0 поверхность мягче, особенно в косом ракурсе. В C2 рельеф глубже на вид и даёт яркие гребни на широких участках стены.
4. На полу 03 в L1 яснее читаются трещины и фактура внутри плит. L0 и L1 сохраняют тёплое пятно справа под факелом. C2 передаёт крупные швы и неровности пола, но мелкий рельеф блестит сильнее, а пятно у правой стены холоднее.
5. На своде 07 разница между L0 и L1 слабее, чем на освещённой кладке. Обе серии Libertatis оставляют углубления между выступами почти чёрными. A и C2 показывают больше дальних контуров, а мелкие блики C2 подчёркивают поверхность свода.
6. Медиана яркости C2 выше L1 на всех восьми позах. По шкале 0–255 пары L1/C2 составляют 12/14 на 03, 15/16 на 04, 17/26 на 02, 8/17 на 06 и 19/27 на 07. Близкая медиана на 03–04 сочетается с разным распределением света. В L1 видны тёплые участки пола и глубокие тени между лампами, в C2 выше фоновая яркость и заметнее холодные блики.
7. Силуэты комнат и крупный рисунок кладки в C2 близки к L1. Решётка за аркой 02, гоблины 04 и 06 и висящие детали потолка в Libertatis меняют читаемость сцены. Эти различия в наполнении учитывались при сравнении света и материалов.

### Следующий проход OpenYAMM

В отдельном mount с LLF сопоставить Felldude с `arxNNNN` и перенести альбедо с масками прозрачности из патча, сохранив UV. Калибровать normal, height и roughness по кладке 05 и полу 03. Использовать L1 как ориентир для мелкого зерна и снизить интенсивность широких бликов C2 на потолках 04–06. На 02, 06–08 сверить уровень фона и глубину тёмных промежутков. Для 05 восстановить пламя у держателя, компактный ореол, частицы и тёплое пятно с быстрым спадом по стене и полу. Генератор карт J13 (`<local>/projects/Medusa-Vision-Docs/research/arx/lab/tools/enhanced_materials.py`)

STATUS: done

## J18. Огонь, одежда сцены, Felldude

В C3 используются восемь камер J12, 1280×960 и отдельный mount. OpenYAMM выводит кадры через Mesa EGL pbuffer с оконным дескриптором Xvfb. В игровом логе подтверждён llvmpipe.

- **Огонь.** Из LLF взяты 38 полудинамических ламп. У 33 активных с флагом `EXTRAS_SPAWNFIRE` поставлена штатная декорация `torch01`. Пять исходно погашенных оставлены выключенными. LLF управляет цветом, радиусом и мерцанием, штатная анимация OpenYAMM рисует пламя для прохода bloom. Привязка `torch01` уменьшена до 76 единиц в mount C3. У факела 05 источник LLF № 264 получил отдельный коэффициент яркости.
- **Одежда сцены.** В BLV добавлены 830 треугольников из полупрозрачных FTS-поверхностей, включая четыре текстуры паутины и накладку факела. Вода пропущена (116 исходных полигонов). Многорежимное смешивание Arx приближено штатным проходом `translucent_faces` с альфой текстуры. Маски паутины ограничены исходной альфой J12, а для вычитающих накладок яркость замен переведена в покрытие чёрного. Весь видимый BLV, включая добавленные грани, повторно сопоставлен с углами LLF. Совпали 44 517 граней, включая все 830 добавленных.
- **Решётка 02.** В DLF есть `fix_inter/porticullis/porticullis.teo`, экземпляр 13, позиция Arx после сдвига FTS примерно (8543, 3105, 9089). Для переноса нужно извлечь меш FTL и его текстуры, применить позу и поворот экземпляра, зарегистрировать декорацию в этом проёме. Для подвижной решётки понадобится также привязка к рычагу и исходное положение ворот. Кровавые пятна стены и пола читаются уже на C2 в цвете материалов. Среди исключённых `POLY_TRANS` отдельной текстуры крови нет.
- **Камень и цвет.** У диэлектриков шероховатость поднята, у камня минимум 0,91, у потолочных и штукатурных текстур 0,97. Sobel теперь работает по мелкой составляющей яркости в масштабе x2, с меньшими амплитудами normal и height. Для тёплой основы LLF умножен на RGB (0,95, 0,81, 0,69). Пресет cinematic grading выключен, чтобы сохранить насыщенность оранжевого.
- **Felldude.** Найдены все 145 замен из дерева L1. Цветовые текстуры подготовлены в x4 от исходного разрешения с сохранением UV. Для вычитающей накладки цвет замен задаёт маску. Для 140 текстур, используемых на исходной геометрии, из этого же цвета пересчитаны карты normal, roughness и height.

### Повтор

Из корня репозитория, с результатами J12, подготовленным `j13/bake-root` и установленным профилем L1:

```bash
safe-heavy-run run --profile openyamm --label j18-geometry -- <local>/projects/Medusa-Vision-Docs/research/arx/lab/tools/j18_run.sh geometry
<local>/.local/share/openyamm-toolchain/python-venv/bin/python -B research/arx/lab/tools/j18_stage.py
safe-heavy-run run --profile openyamm --label j18-export -- <local>/projects/Medusa-Vision-Docs/research/arx/lab/tools/j18_run.sh export
safe-heavy-run run --profile openyamm --label j18-llf -- <local>/projects/Medusa-Vision-Docs/research/arx/lab/tools/j18_run.sh llf
<local>/.local/share/openyamm-toolchain/python-venv/bin/python -B research/arx/lab/tools/j18_materials.py
safe-heavy-run run --profile openyamm --label j18-cook -- <local>/projects/Medusa-Vision-Docs/research/arx/lab/tools/j18_run.sh cook
safe-heavy-run run --profile openyamm --label j18-capture -- <local>/projects/Medusa-Vision-Docs/research/arx/lab/tools/j18_run.sh capture
<local>/.local/share/openyamm-toolchain/python-venv/bin/python -B research/arx/lab/tools/j18_sheet.py
```

### Лист и наблюдения

[Лист J18, L1 | C2 (J13) | C3](../../images/sheet-j18.jpg) включает восемь кадров и вырезки 384×280 в масштабе 1:1 для 05, 04 и 07. На llvmpipe записано восемь разных PNG 1280×960. Кадры C3 (`<local>/projects/openyamm-mapstudio/output/maps/arx_lab/j18/C3`) · Лог тура (`<local>/projects/openyamm-mapstudio/output/maps/arx_lab/j18/game-C3.log`)

- **Огонь на 03–05 и 08.** В кадрах C3 видны языки пламени и тёплые пятна на стенах и полу. На 05 пятно теперь выделяет левую стену и поворот прохода, как в L1. Оно насыщеннее оранжевым, а пол освещён слабее. У пламени мягкое жёлтое свечение. В L1 ядро белее, выше него видны искры и дым, а у C3 на крупном плане различимы две рукояти рядом и пламя смещено вправо относительно корзины Arx.
- **Подвесы и реквизит.** На 03–06 снова видны полупрозрачные детали у потолка. В L1 лучше выделяются отдельные нити. Части накладок C3 видны как плоскости с прямыми краями, особенно над 04 и 05. На 02 кровь на стене и полу сохранилась. Проём остался открытым, поскольку решётка и связанные с ней игровые объекты относятся к DLF. На 04 и 06 также отсутствуют гоблины и часть мелкого реквизита.
- **Потолок и камень.** Широкий белый блик на 04 и точка на 06 ушли. В вырезке потолка 04 95-й процентиль яркости L1 / C2 / C3 составил 23,8 / 101,8 / 26,4 по шкале 0–255. На стене 05 крупный рельеф C2 уступил место мелкому зерну Felldude. Потолок 04 в C3 мягче по фактуре, чем в L1.
- **Свод 07.** Медиана яркости кадра приблизилась к L1 с 26,9 до 19,4 при 18,8 у L1. В C3 всё ещё светлее отдельные дальние уступы, а верхние провалы в L1 глубже. На 08 дальние тёплые точки огня читаются, но рисунок освещения и цвета пещеры отличаются.

Остались точная посадка пламени в корзину Arx, искры и дым, совпадение режимов смешивания подвесов и глубины отдельных теней. Для решётки нужен отдельный перенос объекта DLF и его состояния. Вода пропущена по условию прохода.

STATUS: done

## J19. Решётка, свечение, подвесы, вода

Для C4 используется отдельный mount `arx_lab/j19` и те же восемь поз, что в J18.

- Из PAK извлечены FTL решётки и текстура `(wood) door.jpg`. DLF даёт позицию Arx (8543,01, 3105,08, 9089,30) после сдвига FTS и поворот 89,665° по вертикальной оси. Базовый ASL задаёт закрытое начальное положение. Данные извлечения (`<local>/projects/openyamm-mapstudio/output/maps/arx_lab/j19/extracted/porticullis_0013.json`)
- **Решётка.** Последний ключ `porticullis_close.tea` совпадает с позой FTL. Применён поворот `270° − yaw`, который Libertatis использует для объектов FIX. OpenYAMM получает модель через `indoor_decorations.yml`. Слот декорации 3 выделен решётке в локальной таблице стенда. Для съёмки поставлена закрытая статичная декорация. Движение и события рычага потребуют отдельной привязки.
- **Пламя.** Декорация использует штатную анимацию пламени на камероориентированной плоскости. Держатель OpenYAMM удалён из модели декорации, в кадре остаётся корзина Arx. Маркер LLF № 264 перенесён к ободу корзины. Для ореола добавлена радиальная маска с аддитивным смешиванием OpenYAMM, усилена эмиссия ядра, сила bloom поднята с 36 до 66.
- **Подвесы.** Штатный проход `translucent_faces` смешивает по прямой альфе. Полутоновое покрытие четырёх паутин пересчитано по яркости и исходной маске, края UV смягчены. Для вычитающей накладки факела ослаблены слабые значения покрытия. Текстуры BC7 собраны с mip-цепочками в x1 и x4. Жёсткий порог отсекал бы тонкие нити.
- **Вода.** В помещении 6 из 46 полигонов озера и 70 полигонов водопада получено 212 треугольников. Сохранены координаты и UV FTS. Поверхности используют штатный шейдер жидкости через `engine/liquids/liquids.yml`, для водопада выставлен `FlowDown`. По LLF сопоставлены 44 729 видимых граней. Для прогона llvmpipe плоские отражения воды выключены после тайм-аута снимка 07. Отчёт переноса (`<local>/projects/openyamm-mapstudio/output/maps/arx_lab/j19/llf-transfer.json`)

### Повтор

Из корня репозитория, с готовыми J18 и L1. Каждый вызов запускается отдельной командой.

```bash
safe-heavy-run run --profile openyamm --label j19-geometry -- <local>/projects/Medusa-Vision-Docs/research/arx/lab/tools/j19_run.sh geometry
safe-heavy-run run --profile openyamm --label j19-stage -- <local>/projects/Medusa-Vision-Docs/research/arx/lab/tools/j19_run.sh stage
safe-heavy-run run --profile openyamm --label j19-export -- <local>/projects/Medusa-Vision-Docs/research/arx/lab/tools/j19_run.sh export
safe-heavy-run run --profile openyamm --label j19-llf -- <local>/projects/Medusa-Vision-Docs/research/arx/lab/tools/j19_run.sh llf
safe-heavy-run run --profile openyamm --label j19-cook -- <local>/projects/Medusa-Vision-Docs/research/arx/lab/tools/j19_run.sh cook
safe-heavy-run run --profile openyamm --label j19-capture -- <local>/projects/Medusa-Vision-Docs/research/arx/lab/tools/j19_run.sh capture
safe-heavy-run run --profile openyamm --label j19-sheet -- <local>/projects/Medusa-Vision-Docs/research/arx/lab/tools/j19_run.sh sheet
```

### Лист и наблюдения

На llvmpipe сняты восемь разных PNG 1280×960. На листе L1 | C3 | C4 за восемью общими планами идут вырезки 384×280 в масштабе 1:1. [Лист J19](../../images/sheet-j19.jpg) · Кадры C4 (`<local>/projects/openyamm-mapstudio/output/maps/arx_lab/j19/C4`) · Лог тура (`<local>/projects/openyamm-mapstudio/output/maps/arx_lab/j19/game-C4.log`)

- **02.** Закрытая решётка заполняет проём. Вертикальные прутья и перекладины совпадают с L1 по положению в кадре. В C4 прутья светлее почти чёрных прутьев L1.
- **05.** Пламя стоит над корзиной Arx, в кадре один держатель. Белое ядро и широкий тёплый ореол приблизились к L1. Анимация OpenYAMM даёт более гладкое непрерывное пламя, у L1 выше корзины видны отдельные вспышки и дым. В C4 пятно на левой стене оранжевее, а пол темнее.
- **06.** На C4 тёмные окончания подвесов снова отделяются от потолка. Прямые края полупрозрачных карт менее заметны, чем на C3. Вдоль потолка ещё видна мягкая полоса, нити толще и мягче, чем в L1. У паутин x4 по 9 mip-уровней, у накладки факела 10. При декодировании mip 4 у `arx0143` полутоновую альфу сохранили 160 из 256 текселей.
- **07–08.** У правого края 07 видна часть водопада. На 08 кадр смотрит выше озера. На контрольных ракурсах видны струя водопада и зелёное дно под полупрозрачной сине-зелёной поверхностью озера. В 07–08 белые точки факелов ярче дальнего огня L1. Водопад (`<local>/projects/openyamm-mapstudio/output/maps/arx_lab/j19/water-check/01-waterfall-pool.png`) · Озеро (`<local>/projects/openyamm-mapstudio/output/maps/arx_lab/j19/water-check/01-lake.png`)

STATUS: done

## J27. Итог стенда

[Итоговый лист L1 | C2 | C8](../../images/sheet-final.jpg)
содержит восемь общих планов и вырезки 1:1 для факела 05, стены 02, подвесов 06 и свода 07.
L1 снят в Libertatis с Felldude (J17), C2 — исходная серия OpenYAMM из J13. C8 использует сцену J19
с пламенем, закрытой решёткой, подвесами, водой и текстурами Felldude. Все восемь поз C8 сняты
на OpenGL llvmpipe в 1280×960 при FOV 60°. Проверены уникальность кадров, включённое направленное
запекание и отсутствие Torch Light у партии. На листе сравниваются целые серии, включая исторические
настройки материалов и постобработки C2. Кадры огня взяты в разных фазах анимации.
Кадры C8 (`<local>/projects/openyamm-mapstudio/output/maps/arx_lab/final/C8`) ·
Лог тура (`<local>/projects/openyamm-mapstudio/output/maps/arx_lab/final/work/C8/game.log`)

### Калибровка C8

Сохранены профиль непрерывных чартов C7 из J26, фон, коэффициент отскока и четыре источника направления.
Относительно C7 энергия пяти ламп у 02 (индексы 1, 101, 102, 164, 213) поднята до 2,70×,
трёх ламп у 06 (216, 248, 250) — до 2,00×. Запекаемый факел 05 (247) ослаблен до 0,52×, поскольку
на этой стене C7 уже светлее L1. Проба с общим множителем 0,56× попала в яркость стен, но сильнее
затемнила 07–08. У остальных ламп итогового bake оставлена энергия C7.

Средняя яркость на тех же прямоугольниках стен, что в J25–J26. Rec.709 по RGB снимка, шкала 0–255.

| Поза | L1 | C2 | C7 | C8 | C8 к L1 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 02 | 30,81 | 40,04 | 13,87 | 30,72 | −0,31% |
| 05 | 29,26 | 32,70 | 47,32 | 29,21 | −0,17% |
| 06 | 39,52 | 29,63 | 22,36 | 39,61 | +0,22% |

Пятые процентили C8 на этих стенах составили 4,21 / 8,28 / 5,71, у L1 — 7,85 / 6,27 / 6,99.
Тёмные участки сохранились. Кадровые замеры и контроль C8-off (`<local>/projects/openyamm-mapstudio/output/maps/arx_lab/final/frame-checks.json`)

### Что видно на листе

1. **02, решётка.** В C8 силуэт закрытой решётки занимает тот же проём, что в L1. У C2 проём открыт.
   Прутья C8 светлее, а за ними меньше мелких предметов. На стенде решётка перенесена как статичная декорация.
2. **01–02, распределение света.** На 02 вернулись мелкое зерно и швы кладки, похожие на L1. У C8
   пятна света заметно теплее и контрастнее. На 02 p95 яркости стены 105,57 у C8 против 57,83 у L1.
   Сходное среднее складывается из ярких пятен и глубоких промежутков. Часть ламп Cycles усилена
   по замеру стены, поэтому сильнее высветились и соседние поверхности на 01.
3. **03–04, 06, потолок.** На 04 и 06 исчезли широкие холодные блики C2. Более шероховатые карты
   материала и тёплый свет у факелов приблизили рисунок к L1. На 03 и 04 пол и тёмные части стен
   в C8 читаются слабее, чем в Libertatis, особенно слева от арки 03.
4. **05, кладка.** У факела C8 поры и грани камня читаются сильнее, чем в L1. На повороте сохраняется
   тёмный промежуток, а пол L1 освещён шире. На том же атласе включение направления одновременно
   высветляет выступы и затемняет впадины. p05 и p95 разности яркостей на стене равны −14,96 и +17,08.
   Почти белых пикселей на пробе стены не прибавилось.
5. **05, огонь.** Возвращены пламя в корзине и тёплое пятно рядом. У L1 различимы отдельные вспышки
   и дым выше корзины. Камероориентированная анимация C8 выглядит более сплошной и белой.
6. **06, подвесы и наполнение.** В C8 подвесы вернулись и видны на фоне дальней стены. У L1 их кромки
   и отдельные нити чётче. Смешивание по прямой альфе в C8 даёт мягкую полосу вдоль потолка.
   Гоблины и часть мелкого реквизита L1 в стенд OpenYAMM не перенесены.
7. **07–08, свод.** В C8 сохранились тёмные углубления и отдельные точки дальнего огня, справа на 07
   виден водопад. Libertatis даёт яснее освещённые уступы и сильнее разделяет их с почти чёрными проёмами.
   В C8 локальное запекание с окклюзией и небольшим фоном оставляет большую часть скалы в близких
   тёмных тонах. Медианы кадров 07 и 08 составили 12,49 и 13,91 у C8 против 18,78 и 22,99 у L1.

### Проверки и повтор

`safe-heavy-run run --profile light --label j27-check -- true` вернул `exit=0, completed`.
Проверка зависимостей C8 вернула 0 устаревших bake. У выгрузок v1 и v3 совпадают RGBM и UV.
Пять заново сгенерированных патчей применены к отдельному индексу на `113901f8e`.
Индекс совпал с `3715b4263` из `proto/directional-bake`. [PR и патчи](../../patches/PR.md) ·
Отчёт запекания (`<local>/projects/openyamm-mapstudio/output/maps/arx_lab/final/work/C8/bake/report.json`)

Для повтора нужны входы J19 и J26 и готовая сборка прототипа. Команды запускаются по одной.

```bash
safe-heavy-run run --profile openyamm --label j27-bake-final -- <local>/projects/Medusa-Vision-Docs/research/arx/dirbake/run-j27.sh bake C8 1.0 2.70 2.0 0.52
safe-heavy-run run --profile openyamm --label j27-capture-final -- <local>/projects/Medusa-Vision-Docs/research/arx/dirbake/run-j27.sh capture C8
safe-heavy-run run --profile openyamm --label j27-capture-off-final -- <local>/projects/Medusa-Vision-Docs/research/arx/dirbake/run-j27.sh capture C8-off
safe-heavy-run run --profile light --label j27-measure -- <local>/projects/Medusa-Vision-Docs/research/arx/dirbake/run-j27.sh measure C8
safe-heavy-run run --profile light --label j27-sheet-final -- <local>/projects/Medusa-Vision-Docs/research/arx/dirbake/run-j27.sh sheet
safe-heavy-run run --profile light --label j27-stale-final -- <local>/projects/Medusa-Vision-Docs/research/arx/dirbake/run-j27.sh stale
```

STATUS: done

## J28. Шум запекания

`safe-heavy-run run --profile light --label j28-check -- true` вернул `exit=0, completed`.
Архивный отчёт опубликованного C8 фиксирует 20 сэмплов Cycles. Это исходный бейк в сравнении.
Отчёт C8 (`<local>/projects/openyamm-mapstudio/output/maps/arx_lab/final/work/C8/bake/report.json`)

### Профиль и замеры

В Blender 5.3 пекарь запекает albedo и геометрические нормали в UV. CPU-фильтр OIDN обрабатывает
каждый чарт как отдельное HDR-изображение, дополняя поля и отверстия покрытыми текселями из того же чарта.
Так же фильтруются отдельные проходы ламп перед вычислением знакового момента. RGBM и направление
получают общее поле из ближайших покрытых текселей.
`denoise` по умолчанию включён с `continuous_charts`, его можно задать явно для любого профиля.
Общий бюджет Cycles остаётся 128 сэмплов по умолчанию. Коммит `025067734` в `proto/directional-bake`.

В C9 использованы те же лампы, экспозиция и UV, что в C8. RMSE измерен относительно запекания
на 256 сэмплах без OIDN с тем же seed, по 166 237 покрытым текселям с яркостью эталона > 0,05
и по 6 260 текселям с длиной эталонного вектора > 0,05. Секунды Cycles включают подготовку после
упаковки UV и проходы направляющих. Отдельно замерен CPU-фильтр. Сборка sidecar и съёмка в эти числа не входят.

| Вариант | Сэмплы | Подготовка и Cycles, с | OIDN, с | Сумма, с | `.lighting` v3, Б | RMSE яркости RGBM | RMSE момента |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| C8 | 20 | 18,3 | 0 | 18,3 | 3 418 681 | 0,15124 | 0,23391 |
| Проба с OIDN | 48 | 41,4 | 9,3 | 50,7 | 3 438 564 | 0,06920 | 0,14780 |
| Проба без OIDN | 96 | 45,1 | 0 | 45,1 | 3 446 370 | 0,06157 | 0,13741 |
| C9 с OIDN | 96 | 58,8 | 9,5 | 68,3 | 3 442 266 | 0,05218 | 0,12029 |
| Контроль без OIDN | 256 | 51,9 | 0 | 51,9 | 3 446 754 | — | — |

Для C9 выбраны 96 сэмплов. При переходе с 48 сэмплов ошибка яркости стала меньше на 25%, ошибка
момента — на 19%. Относительно C8 ошибки снизились на 65% и 49%, sidecar вырос на 23 585 Б (0,69%).
При одинаковых 96 сэмплах OIDN снижает ошибки на 15% и 12%, подготовка направляющих и фильтрация
прибавляют суммарно 23,2 с.
Замеры атласа (`<local>/projects/openyamm-mapstudio/output/maps/arx_lab/final/bake-checks-c9.json`) ·
Отчёт C9 (`<local>/projects/openyamm-mapstudio/output/maps/arx_lab/final/work/C9/bake/report.json`)

### Кадры

[Лист L1 | C8 | C9](../../images/sheet-final-c9.jpg)
содержит восемь общих планов и крупные планы 1:1 для стен 01/02, пола 06, свода 07 и кладки у факела 05.
Сняты восемь уникальных кадров C9 в 1280×960 на OpenGL llvmpipe. Сценарий подтвердил отсутствие Torch Light
у партии. Фазы декоративного пламени различаются.

- На стенах 01 и 02 ушли крупные неровные светлые и тёмные пятна. На полу 06 исчезла пятнистая полоса,
  остались границы плит и плавный переход в тень. Пятый процентиль яркости пола вырос с 2,14 до 2,35 из 255.
- Средняя яркость контрольной стены 02 выросла с 30,72 у C8 до 63,79 у C9. Контроль без OIDN на 256
  сэмплах дал 68,89 на том же участке. Замер J27 на 20 сэмплах попадал в L1 на этой стене, а C9 фиксирует
  освещение с калибровкой ламп J27 и публикует новый замер.
- В вырезке кладки 05 вклад направления по p05/p95 составляет −8,62 / +12,20 из 255. Рельеф у факела
  и затемнение за ним видны на листе. Включение направления не добавило почти белых пикселей.
- На своде 07 и скале 08 ушли отдельные светлые разводы. Пещеры остаются темнее L1, дальние огни и тёмные проходы
  читаются. Медианы вырезки свода 07 и кадра 08 изменились с 12,35 / 13,91 у C8 до 12,35 / 14,28 у C9.
  У контроля без OIDN на 256 сэмплах медианы 12,35 / 14,49.
  Кадровые замеры (`<local>/projects/openyamm-mapstudio/output/maps/arx_lab/final/frame-checks-c9.json`)

### Проверки и повтор

Прошли 19 тестов геометрии запекания. У C8, C9 и контроля совпали UV и покрытие. В C9 выгрузки v1 и v3
дают одинаковые RGBM и UV. Повтор композиции из сохранённых проходов дал побайтно те же файлы v1 и v3.
`stale_bakes.py --check` вернул 0 устаревших бейков. Шесть патчей из `git format-patch 113901f8e..025067734`
применены к отдельному индексу. Он совпал с деревом `025067734`.
[PR и патчи](../../patches/PR.md)

Для повтора нужны исходные файлы C8, стенд J26 и готовый бинарник прототипа. Команды запускаются по одной.

```bash
safe-heavy-run run --profile openyamm --label j28-bake-c9 -- <local>/projects/Medusa-Vision-Docs/research/arx/dirbake/run-j28.sh bake C9 96 oidn
safe-heavy-run run --profile openyamm --label j28-capture-c9 -- <local>/projects/Medusa-Vision-Docs/research/arx/dirbake/run-j28.sh capture C9
safe-heavy-run run --profile openyamm --label j28-capture-off -- <local>/projects/Medusa-Vision-Docs/research/arx/dirbake/run-j28.sh capture C9-off
safe-heavy-run run --profile light --label j28-sheet -- <local>/projects/Medusa-Vision-Docs/research/arx/dirbake/run-j28.sh sheet
safe-heavy-run run --profile openyamm --label j28-recompose-c9 -- <local>/projects/Medusa-Vision-Docs/research/arx/dirbake/run-j28.sh recompose C9
safe-heavy-run run --profile light --label j28-stale-c9 -- <local>/projects/Medusa-Vision-Docs/research/arx/dirbake/run-j28.sh stale
safe-heavy-run run --profile light --label j28-geometry -- <local>/.local/share/openyamm-toolchain/python-venv/bin/python -B -m unittest discover -s <local>/projects/openyamm-dirbake-proto/checkout/tools/lighting -p test_bake_geometry.py
```

Контроль и пробы получаются через `bake C9-ref 256 off`, `bake C9-s48 48 oidn` и `bake C9-raw96 96 off`.
После `capture C9-ref` команда `measure-frames` пересчитывает кадровые замеры,
`measure C9-s48 C9-raw96 C9` — замеры атласа.

STATUS: done
