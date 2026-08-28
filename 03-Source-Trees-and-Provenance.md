# Выбор исходников и фиксация provenance

## Рабочий набор

| Путь | Репозиторий | Закреплённая ревизия |
| --- | --- | --- |
| `device/xiaomi/fleur` | `mt6781-devs/android_device_xiaomi_fleur` | `45289f6f6e94fc90870d27477d42a89c735fcff5` |
| `vendor/xiaomi/fleur` | `z3rh0/proprietary_vendor_xiaomi_fleur` | `9430b0e8c9e7915fcac5257c21d1c539acaf94c6` |
| `kernel/xiaomi/mt6781` | `mt6781-devs/android_kernel_xiaomi_mt6781` | `9996b68a1808b38f2f9e7798b26479e721bc2a84` |
| `hardware/mediatek` | `mt6781-devs/android_hardware_mediatek` | `8d18fc6d5b3a63fe2abf9e935947f71c484db291` |
| `device/mediatek/sepolicy_vndr` | `mt6781-devs/android_device_mediatek_sepolicy_vndr` | `dc6d099b7a1b85a38151b80e675684888ef22683` |
| `hardware/xiaomi` | `LineageOS/android_hardware_xiaomi` | `1ad18efb60bc5c3cf794213fb29822837e38c1f8` |

Manifest находится в `manifests/fleur-lineage-23.2.xml`. Скрипт синхронизации не доверяет только имени ветки: после загрузки он сравнивает фактический `HEAD` каждого проекта с указанным SHA и сохраняет полный `repo manifest -r`.

## Как оценивались альтернативы

- Современный crDroid для `fleur` подтвердил применимость тех же device/vendor/kernel веток.
- Infinity X подтвердил актуальность device/vendor, но его изменённое KernelSU/SUSFS-ядро исключено из чистой базы.
- Исторический LineageOS 20 tree использовался только для сравнения структуры зависимостей.
- На XDA и 4PDA не нашлось более убедительного воспроизводимого набора LineageOS 23.x с полным manifest.
- Xiaomi Firmware Updater использовался для проверки происхождения firmware, а не как источник Android framework.

## Почему нужны SHA, а не только ветки

Ветка `lineage-23.2` меняется. Одинаковая команда через месяц может получить новый device tree, новый HAL и старый vendor. Фиксация SHA делает результат объяснимым: можно определить, какой именно набор собрался и какой патч к нему применён.

## Обновление источников

Нельзя просто заменить все SHA на текущие HEAD. Сначала обновляется один логический слой, затем запускаются тесты, патчи проверяются на применимость и выполняется инкрементальная сборка. Если upstream уже включил исправление, соответствующий patch должен стать `already applied` либо быть осознанно удалён вместе с тестом.
