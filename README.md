![Ninja Gaiden Black Recompiled](docs/images/banner.png)

# Ninja Gaiden Black Recompiled — русская версия (RUS)

**ПК-порт Ninja Gaiden Black со статической рекомпиляцией, переработанный под русский перевод диска
`[RUS] Ninja Gaiden Black [Rus/Eng/RegionFREE]`.**

Оригинальный проект — **[gamboozino/ngbrecomp](https://github.com/gamboozino/ngbrecomp)** (автор:
**gamboozino**). Этот репозиторий — его форк: тот же порт и тот же движок, плюс правки, чтобы игра
работала с русским переводом, у которого перерисован шрифт игры и изменены данные `.rdata`/`.data`.
Всё, что делает оригинал (установка с вашего диска, Vulkan-рендерер, 16:9/21:9, клавиатура и мышь,
читерские опции, аркада Ninja Gaiden на автомате в баре Хана), работает и здесь.

**Текущая версия — 1.1.0** (основа: upstream `v1.1.0`). Вместе с этой базой приехали возможности 1.1.0:
перерисованные меню порта с прокруткой, громкости и «Default Settings» в паузе, Field of View,
выбор костюмов, «Lock Cheats», свои драйверы GPU на Android и вибрация, исправления игровых багов.

**Игра не входит в репозиторий.** Нужен ваш собственный образ диска: подойдёт как русский перевод
`[RUS] Ninja Gaiden Black [Rus/Eng/RegionFREE]`, так и оригинальный релиз NTSC-U (Title ID `5443000D`).
При первом запуске программа просит образ диска и устанавливает из него игру (около 6 ГБ).

## Благодарности

- **[gamboozino](https://github.com/gamboozino)** и участники проекта
  [ngbrecomp](https://github.com/gamboozino/ngbrecomp) — весь порт, рекомпилятор, рендерер, документация.
  Этот репозиторий — лишь правки поверх их работы.
- **[xboxrecomp](https://github.com/sp00nznet/xboxrecomp)** — рекомпилятор и рантайм Xbox, включённые в проект.
- Авторам русской локализации `[RUS] Ninja Gaiden Black [Rus/Eng/RegionFREE]` — за сам перевод.
- Оригинальная игра — © Team Ninja / Tecmo. Данные игры здесь не распространяются.

## Чем эта версия отличается от оригинала

Правки нужны из-за особенностей русского перевода: в нём заменены заглавные латинские буквы в шрифте
игры на кириллицу, а данные `.rdata`/`.data` не совпадают с retail-релизом (сам код игры — `.text` —
байт в байт совпадает с retail USA, поэтому рекомпиляция корректна).

1. **Диск принимается автоматически** (`src/install.c`). Оригинал сверял хэши всех секций `default.xbe`
   и отказывал переводу. Теперь проверяются раскладка секций (адреса, размеры в памяти и в файле,
   флаги) и код (`.text` и импорт-секции), а данные (`.rdata`, `.data`, `$$XTIMAGE`, `$$XSIMAGE`,
   `.XTLID`) могут отличаться — то есть перевод проходит проверку сам, без `NGB_ANY_XBE`. В лог
   пишется Title ID, название диска и какие секции отличаются.
2. **`NGB_OWN_FONT=1`** (`src/pause_tab.c`, `src/pc_menu.c`, `src/main_menu.c`) — режим для дисков
   с переведённым шрифтом:
   - страницы самого порта (настройки, вкладки, диалоги) рисуются встроенными шрифтами порта
     (Liberation Serif, EB Garamond), а не шрифтом игры;
   - строки, которые рисует движок игры (пункты главного меню, строки настроек), пишутся строчными
     буквами — в переводе строчная латиница не тронута;
   - буквы на клавишах в разделе CONTROLS набираются шрифтом порта, а не берутся из картинок игры
     (в переводе они кириллические).
   На оригинальном retail-диске режим не нужен и не включается.

Автор оригинала [закрыл запрос](https://github.com/gamboozino/ngbrecomp/issues/297) как вне области
поддержки: порт официально поддерживает только retail USA, а переводы — забота форков вроде этого.

## Установка

### Windows

1. Скачайте `NinjaGaidenBlack-windows-x64.zip` со страницы [Releases](../../releases) и распакуйте.
2. Положите рядом с `NinjaGaidenBlack.exe` файл `env.txt` (для русского перевода — обязательно):

   ```ini
   NGB_OWN_FONT=1
   ```

3. Запустите `NinjaGaidenBlack.exe` и укажите образ диска (`.iso`, `.xiso`, `.7z`/`.zip` с ним)
   или папку с извлечёнными файлами игры.

Игра установится в `%LOCALAPPDATA%\NinjaGaidenBlack\game` (в портативном режиме — в `userdata`
рядом с программой). Сохранения — там же, настройки — в `%APPDATA%\NinjaGaidenBlack`.
Нужен Windows 10/11 x64 и видеокарта с драйверами Vulkan 1.3.

### Linux

Соберите AppImage сами (`packaging/appimage/build.sh`) или возьмите сборку из
[релизов оригинала](https://github.com/gamboozino/ngbrecomp/releases) — она не содержит правок этого
форка, поэтому русский диск там запустится только с `NGB_ANY_XBE=1`, а надписи порта будут кривыми.

### Android

APK из этого форка пока не собран; официальный APK — в
[релизах оригинала](https://github.com/gamboozino/ngbrecomp/releases). Инструкции по сборке ниже.

## Опции (`env.txt`)

Файл `env.txt` рядом с программой или рядом с сохранениями; по одному `NAME=value` в строке,
`#` — комментарий. Переменные окружения имеют приоритет.

| Опция | Что делает |
|---|---|
| `NGB_OWN_FONT=1` | Страницы порта — своими шрифтами; строки, которые рисует игра, — строчными; клавиши в CONTROLS — латиницей. Нужно для русского перевода. |
| `NGB_ANY_XBE=1` | Запустить диск, чей код не совпадает с retail-релизом (на свой риск). Для русского перевода **не нужен**. |
| `NGB_GAME_DIR=<путь>` | Взять файлы игры из указанной папки. |
| `NGB_SAVE_DIR=<путь>` | Другая папка для игры и сохранений. |

Остальные опции 1.1.0 (`NGB_GPU_DRIVER`, `NV2A_TEX_DUMP`, `NGB_RENDERER`, `NGB_CHEATS` и прочие) —
как в оригинальном проекте, см. его README и `docs/TECHNICAL.md`.

## Сборка из исходников

Нужны: git, Python 3, CMake, Ninja, clang; для Windows-сборки — Docker (кросс-сборка через
llvm-mingw и MSYS2 CLANG64), для Android — Android SDK/NDK, для AppImage — Docker.

```sh
# 1. Сторонние исходники (Vulkan headers, volk, VMA, SPIRV-Reflect, xxHash, stb)
xboxrecomp/third_party/fetch.sh

# 2. Генерация рекомпилированного кода из ВАШЕГО образа диска (не коммитится)
tools/pipeline.sh /path/to/Ninja_Gaiden_Black.iso

# 3. Аркада Ninja Gaiden (автомат в баре Хана и экран ARCADE): английская и японская версии
tools/pipeline_trilogy.sh
tools/pipeline_trilogy.sh tomoe

# 4. Windows x64 (zip) — из Linux/контейнера, кросс-компиляция llvm-mingw
packaging/windows/build.sh
# -> build/windows-release/NinjaGaidenBlack-windows-x64.zip

# 5. Linux AppImage (в Docker)
packaging/appimage/build.sh
# -> build/appimage/NinjaGaidenBlack-x86_64.AppImage

# 6. Android arm64 (APK), нужны ANDROID_HOME + NDK
packaging/android/build.sh
# -> build/android-release/NinjaGaidenBlack-android-arm64.apk
```

Для локальной разработки на Linux:

```sh
cmake -S . -B build/linux -G Ninja -DCMAKE_C_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++
ninja -C build/linux
build/linux/NinjaGaidenBlack
```

Сгенерированный код большой — при сборке ограничивайте память
(`systemd-run --user --scope -p MemoryMax=14G ...`). Подробности — в `AGENTS.md` и `CONTRIBUTING.md`.

## Релизы

В релизах публикуются только **программы** (без данных игры):

- `NinjaGaidenBlack-windows-x64.zip` — Windows x64 (SDL3/sdl2-compat, как в 1.1.0);
- `NinjaGaidenBlack-x86_64.AppImage` (+ `.zsync` для AppImageUpdate) — Linux x86_64;
- `NinjaGaidenBlack-android-arm64.apk` — Android arm64 (подписан отладочным ключом);
- `SHA256SUMS.txt` — контрольные суммы (`Get-FileHash <файл> -Algorithm SHA256`).

Все три пакета собраны из этого дерева исходников (1.1.0 + правки форка) и лежат в релизе. Сборка ведётся из этого дерева исходников
на диске `[RUS] Ninja Gaiden Black [Rus/Eng/RegionFREE]`; каталог `src/recomp/gen` с
рекомпилированным кодом в репозитории не хранится — он генерируется из вашего образа диска.

## Известные ограничения

- Значения `On/Off` в некоторых строках настроек остаются на языке игры (в русском переводе — кириллицей):
  это строки самой игры, общие с её меню OPTIONS, и их замена ломает русский текст.
- Правки проверялись на образе `[RUS] Ninja Gaiden Black [Rus/Eng/RegionFREE]`; на оригинальном
  NTSC-U-диске порт ведёт себя как оригинальный.
- Остальные известные проблемы — см. [оригинальный проект](https://github.com/gamboozino/ngbrecomp).

## Лицензия

GPL-3.0 — см. [LICENSE](LICENSE) (лицензия оригинального проекта). Сторонние компоненты и их
лицензии — [THIRD_PARTY.md](THIRD_PARTY.md) и каталоги `licenses` в релизах.

