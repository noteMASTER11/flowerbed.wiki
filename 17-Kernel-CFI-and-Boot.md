# Ядро MT6781, CFI и bootfreeze

## Наблюдавшийся отказ

После возврата с тестовых прошивок исходный LineageOS мог зависать на splash/boot animation. Повторная запись официальной ROM и затем того же LineageOS не устраняла проблему. Сравнение boot images и запуск с альтернативными kernel/ramdisk-комбинациями сузили источник до ядра.

## Причина

В MDPM v2 структура содержала function pointer с обобщённой сигнатурой на `unsigned int`, тогда как реальная функция принимала enum-типы:

```c
enum tx_rat_type rat
enum mdpm_power_type power_type
```

При включённом Clang CFI вызов через несовпадающую сигнатуру отвергался. Отключение CFI могло скрыть симптом, но ухудшало защиту и не исправляло типовую ошибку.

## Исправление

Патч:

```text
patches/android_kernel_xiaomi_mt6781/
0001-mdpm-cfi-function-pointer-signature.patch
```

меняет декларацию function pointer на фактические enum-типы. Конфигурация сохраняет:

```text
CONFIG_CFI=y
CONFIG_CFI_CLANG=y
CONFIG_LTO_CLANG=y
```

## Как проверялось

- сохранялся SHA-256 исходного boot image с дефектным ядром;
- создавались диагностические boot images: stock kernel + Lineage ramdisk, crDroid kernel + Lineage ramdisk, варианты CFI/SCS;
- исправленный boot был прошит отдельно и аппаратно проверен;
- зафиксирован `hardware_tested_fixed_boot_sha256`;
- target-files provenance проверяет не только сырой SHA boot image, но и нормализованное содержимое kernel/DTB/ramdisk, чтобы повторная AVB-подпись не маскировала старое ядро;
- patch должен применяться прямо либо определяться как уже применённый через reverse-check.

## Почему нельзя просто подменить `boot.img`

Boot, vbmeta и target-files должны происходить из одной контролируемой операции. Ручная подмена исправленного `boot.img` в уже подписанном наборе ломает AVB/provenance и затрудняет воспроизведение. Правильная последовательность:

1. применить kernel patch;
2. инкрементально пересобрать target-files без удаления `out`;
3. зафиксировать build provenance;
4. post-build подписать новый target-files;
5. проверить, что signed boot содержит аппаратно проверенный kernel content.

## A/B и первый перезапуск

В одном успешном тесте после прошивки система один раз перезапустилась для сброса/инициализации state и затем загрузилась. Это не следует автоматически считать bootloop. Настоящий bootfreeze диагностируется по повторяемости, активному slot, boot reason, `pstore`/last_kmsg и логам init/zygote, а не только по длительности первой анимации.
