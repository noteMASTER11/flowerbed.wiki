# Firmware, A/B и динамические разделы

## Три разных класса данных

1. **Android logical partitions**: `system`, `system_ext`, `product`, `vendor`, `odm`; размещаются внутри физического `super`.
2. **Загрузочные разделы**: `boot`, `dtbo`, `vbmeta*`; находятся отдельно и имеют A/B-варианты.
3. **Firmware**: `lk`, modem, DSP, TEE и другие MediaTek-компоненты, которые запускаются до Android framework.

## Закреплённый firmware-набор

Vendor tree соответствует набору `OS1.0.10.0.TKEINXM` (India) для десяти образов после учёта допустимого нулевого padding. `logo.img` закреплён отдельным хешем. Полный список:

```text
audio_dsp  gz  lk  logo  md1img  pi_img
preloader_raw  scp  spmfw  sspm  tee
```

Точные размеры и SHA-256 находятся в `sources/firmware.json`.

## Firmware внутри OTA

Device/vendor configuration добавляет эти 11 имён в `AB_OTA_PARTITIONS`. Поэтому стандартный LineageOS OTA переносит firmware внутри `payload.bin`; отдельный firmware ZIP перед Recovery-установкой не требуется.

Проверяющий скрипт извлекает каждый раздел через официальный `ota_extractor` и сравнивает его с закреплённым vendor-файлом. Допускается только нулевой хвост, добавленный генератором образа; любое другое отличие считается ошибкой.

## Virtual A/B

OTA обновляет неактивный slot и переключает загрузку транзакционно. Штатный fastboot update ZIP использует `update-super`, затем пишет logical partitions. SPFT reference package устроен иначе: он содержит цельный `super.img` и явно включает согласованные A-разделы в scatter XML.

## Почему preloader отключён в SPFT

В vendor tree находится `preloader_raw.img`, а официальный SPFT-шаблон ожидает `preloader_fleur.bin` формата bootloader download agent. Эквивалентность не доказана. Поэтому `preloader_raw.img` присутствует в пакете для provenance, но `preloader` и `preloader_backup` имеют `is_download=false` и `file_name=NONE`.

По той же причине отключены `cust`, `rescue`, `userdata`, B-slot и неизвестные записи официального шаблона. Это предотвращает запись файлов, которых нет или которые не относятся к собранной LineageOS.
