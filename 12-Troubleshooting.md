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

## Метод диагностики

Всегда сохраняйте полный лог и находите первый причинный `FAILED`/`ERROR`, а не последнюю строку `ninja failed`. Формулируйте одну гипотезу, делайте минимальное изменение, добавляйте regression test и повторяйте ту же цель с сохранённым `out`.
