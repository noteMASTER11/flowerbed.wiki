# Синхронизация исходников и compatibility-патчи

## Синхронизация

```bash
cd ~/src/flowerbed
scripts/ubuntu/sync.sh ~/android/lineage-23.2
```

Скрипт выполняет:

1. `repo init` официального `LineageOS/android` на ветке `lineage-23.2`;
2. установку `manifests/fleur-lineage-23.2.xml` в `.repo/local_manifests`;
3. `repo sync -c --force-sync --optimized-fetch --prune --no-tags -j8` в PTY;
4. проверку закреплённых SHA;
5. применение compatibility-патчей;
6. сохранение разрешённого manifest snapshot.

Повторный запуск безопасен и предназначен для продолжения оборванной загрузки. Не удаляйте `.repo` после сетевого сбоя.

## Зачем патчи хранятся отдельно

Device tree был близок к рабочему, но немного отстал от изменений LineageOS 23.2 и общих MediaTek-репозиториев. Вместо ручного редактирования checkout исправления оформлены как отдельные patch-файлы:

1. `0001` меняет устаревший модуль memtrack на реально существующий `android.hardware.memtrack-service.mediatek`.
2. `0002` удаляет повторное объявление `vendor_dynamic_sensor_prop`.
3. `0003` удаляет три повторных `genfscon` для Mali sysfs.
4. `0004` удаляет повторный prefix `vendor.dynamic_sensor.`.
5. `0005` оставляет общий MediaTek-контекст для `ro.vendor.vt.`.
6. `0006` задаёт market/model properties для Redmi Note 11S и POCO M4 Pro, не меняя codename `fleur`, product target и partition identity.

Отдельный kernel patch `patches/android_kernel_xiaomi_mt6781/0001-mdpm-cfi-function-pointer-signature.patch` исправляет тип function pointer в MDPM: вместо `unsigned int` используются фактические enum-типы `tx_rat_type` и `mdpm_power_type`. CFI остаётся включённым.

`scripts/ubuntu/apply_patches.sh` проверяет состояние через `git apply --check` и `git apply --reverse --check`. Поэтому патч либо применяется, либо определяется как уже применённый; неожиданный конфликт останавливает процесс.

## Контроль после sync

```bash
cd ~/android/lineage-23.2
repo status
git -C device/xiaomi/fleur status --short
repo manifest -r > /tmp/fleur-resolved.xml
```

Изменения в `device/xiaomi/fleur` после sync должны соответствовать шести опубликованным патчам, а в `kernel/xiaomi/mt6781` — одному MDPM/CFI-патчу. Любое другое изменение следует объяснить до компиляции.
