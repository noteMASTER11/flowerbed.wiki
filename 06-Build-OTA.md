# Сборка Recovery OTA

## Основная команда

```bash
cd ~/src/flowerbed
scripts/ubuntu/build.sh --jobs 8 --verbose ~/android/lineage-23.2
```

Скрипт:

- проверяет, что workspace находится на Linux-файловой системе;
- включает ccache;
- выполняет `source build/envsetup.sh` без несовместимого `nounset`;
- запускает `breakfast fleur`;
- при `--verbose` устанавливает `SOONG_UI_NINJA_ARGS=-v`;
- выполняет `m bacon -j8`;
- пишет полный лог и JSON metadata.

## Ручной эквивалент

```bash
cd ~/android/lineage-23.2
export USE_CCACHE=1
export CCACHE_EXEC="$(command -v ccache)"
source build/envsetup.sh
breakfast fleur
m bacon -j8
```

## Где результат

```bash
PRODUCT_OUT=~/android/lineage-23.2/out/target/product/fleur
find "$PRODUCT_OUT" -maxdepth 1 -type f \
  \( -name 'lineage-23.2-*-fleur.zip' -o -name 'boot.img' \) -ls
```

Успешный Recovery-артефакт этой работы:

```text
lineage-23.2-20260828-UNOFFICIAL-fleur.zip
```

## Повторная сборка после ошибки

Исправьте первый причинный error и повторите ту же команду. Ninja использует существующий `out`, а ccache возвращает подходящие объекты. Низкий процент после рестарта не означает, что все 200 тысяч целей строятся заново: новый граф содержит только ещё нужные или затронутые узлы.

## Дополнительные цели

После OTA можно получить штатный fastboot-пакет:

```bash
cd ~/android/lineage-23.2
source build/envsetup.sh
breakfast fleur
m updatepackage -j8
```

Для SP Flash Tool нужен цельный sparse `super.img`:

```bash
m superimage -j8
```

Эти цели используют уже собранные образы. Не очищайте `out` между ними.
