# Реальные ошибки сборки и решения

## 1. `namespace hardware/xiaomi does not exist`

Ошибка Soong:

```text
vendor/xiaomi/fleur/Android.bp: module "soong_namespace":
namespace hardware/xiaomi does not exist
```

Причина: vendor tree объявляет namespace-зависимость, которой не было в local manifest. Решение: добавить и закрепить `LineageOS/android_hardware_xiaomi` для `lineage-23.2`.

## 2. Несуществующий memtrack module

Kati остановился на:

```text
lineage_fleur.mk includes non-existent modules in PRODUCT_PACKAGES
android.hardware.memtrack-service.mediatek-mali
```

В актуальном `hardware/mediatek` модуль называется `android.hardware.memtrack-service.mediatek`. Patch `0001` меняет ссылку в `device.mk`.

## 3. Duplicate declaration `vendor_dynamic_sensor_prop`

На 63% полного графа `checkpolicy` обнаружил повторное объявление типа. Общая MediaTek policy уже определяет этот property type, поэтому локальная строка удалена patch `0002`.

## 4. Duplicate Mali `genfscon`

Следующая инкрементальная попытка обнаружила повтор:

```text
duplicate entry for genfs entry
(sysfs, /devices/platform/13000000.mali/dvfs_period)
```

Та же общая policy содержит `dvfs_period`, `js_ctx_scheduling_mode` и `js_scheduling_period`. Patch `0003` удаляет локальные дубликаты, не отключая SELinux и не добавляя permissive.

## 5. Duplicate property prefix `vendor.dynamic_sensor.`

`odm_property_contexts_test` обнаружил одинаковый prefix в объединённом наборе contexts. Patch `0004` удаляет локальный дубль.

## 6. Duplicate property prefix `ro.vendor.vt.`

После предыдущего исправления тест показал следующий независимый конфликт. Patch `0005` оставляет определение из общей MediaTek policy и удаляет локальную строку.

## 7. Сборка «снова с 0%»

После патча Ninja пересчитывает новый остаточный граф. Число целей могло измениться с `208262` до `75922`, а затем до `19839`. Это продолжение инкрементальной сборки. Не очищайте `out`.

## 8. Память WSL

При 8–16 GB WSL активно использовал swap и производительность падала. Проверенная конфигурация — 20 GB RAM, 32 GB swap, `-j8`. При OOM сохраняйте `dmesg`, `free -h`, limit WSL и первый упавший процесс. Снижение `-j` безопаснее случайных изменений исходников.

## 9. Закрылось окно — остановилась сборка

Процесс был связан с жизненным циклом терминала. Используйте `tmux`/`screen` либо отдельную Scheduled Task и маркер завершения. Лог должен жить в Linux filesystem и обновляться независимо от UI.

## 10. SPFT требует `download_agent/flash.xml`

Legacy scatter XML не является верхнеуровневым Download-XML SP Flash Tool V6. Правильный файл — `images/download_agent/flash.xml`; рядом обязаны быть `DA_BR.bin` и `flash.xsd`. Authentication при этом не требуется.

## 11. Baseband пуст, хотя `md1img` прошит

Не делайте вывод только по наличию modem image. Проверьте `vendor.mtk.md1.status`, CCCI и kernel log. Строки `MD_BOOT_HS2_FAIL`, `early exception detected` и `nvram_main.c` указывают на modem/NVRAM handshake. Если тот же отказ воспроизводится в stock/engineering/crDroid, причина не в Lineage framework.

После SPFT `Format All` вероятна потеря per-device NVRAM/NVDATA. Чужой полный NVRAM-дамп не является корректным решением. Подробности: [[Радиомодуль, IMEI и NVRAM|16-Radio-NVRAM-and-META]].

## 12. Bootfreeze после возврата к LineageOS

На `fleur` найдено несовпадение MDPM callback signature, которое срабатывает при включённом CFI. Не отключайте CFI как постоянное решение. Примените kernel patch и пересоберите target-files инкрементально. Подробности: [[Ядро, CFI и bootfreeze|17-Kernel-CFI-and-Boot]].

## 13. Signed ROM загружается без SystemUI и телефонии

Если APK уже подписаны новым platform key, а SELinux `mac_permissions.xml` всё ещё содержит test certificate, privileged packages попадут в неправильные домены. Симптомы: SystemUI crash-loop, `u:r:priv_app`, AVC на системные properties, отсутствие phone services и пустой Baseband.

Permissive может подтвердить гипотезу, но не является исправлением. Нужно переписать все соответствующие policy documents и проверить точную топологию до создания OTA.

## 14. Recovery сообщает duplicate entry в `otacerts.zip`

Причинный пример:

```text
Failed to open /system/etc/security/otacerts.zip: Duplicate entries in archive
kDownloadMetadataSignatureVerificationError (25)
```

Проверяйте вложенные ZIP в BOOT и SYSTEM через `ZipInfo`, а не только `namelist()`/последний payload. В каждом должен быть единственный `releasekey.x509.pem`. Пакет `20260829T145842Z` непригоден.

## 15. Verifier падает с `No space left on device`, хотя на диске сотни ГБ

Проверьте `df -hT /tmp`. В WSL `/tmp` может быть отдельным tmpfs около половины RAM-limit. Укажите `TMPDIR` на ext4 VHDX:

```bash
mkdir -p ~/android/lineage-23.2/out/verify-tmp
TMPDIR=~/android/lineage-23.2/out/verify-tmp python3 scripts/ubuntu/verify_signed_release.py ...
```

Не объявляйте пакет проверенным после инфраструктурного падения verifier.

## 16. Recovery перешло на другой slot

Virtual A/B OTA пишет неактивный slot. Запрос Recovery перезапустить Recovery и появление другого slot могут быть штатной частью установки. Но при `Total xfer: 0.00x` и metadata signature error пакет не был применён; не переключайте slot вслепую и сначала сохраните recovery log.

## Метод диагностики

Всегда сохраняйте полный лог и находите первый причинный `FAILED`/`ERROR`, а не последнюю строку `ninja failed`. Формулируйте одну гипотезу, делайте минимальное изменение, добавляйте regression test и повторяйте ту же цель с сохранённым `out`.
