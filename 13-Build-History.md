# Хронология bring-up LineageOS 23.2 для `fleur`

Эта страница фиксирует не только итог, но и последовательность реальных отказов. Она полезна при обновлении LineageOS или замене одного из device-specific деревьев: повторение старой ошибки обычно означает, что один из исправляющих патчей перестал применяться либо исходники были смешаны с другой ревизией.

## Исходная конфигурация

- продукт: `lineage_fleur-userdebug`;
- платформа: LineageOS 23.2 / Android 16;
- среда: Ubuntu под WSL2;
- параллелизм: `-j8`;
- лимит WSL2: 20 ГБ RAM и 32 ГБ swap;
- `ccache`: 100 ГБ;
- device-specific исходники: закреплённые ревизии из [[Исходники и provenance|03-Source-Trees-and-Provenance]].

## 1. Отсутствующий namespace Xiaomi

Первый запуск Soong завершился сообщением:

```text
vendor/xiaomi/fleur/Android.bp: module "soong_namespace":
namespace hardware/xiaomi does not exist
```

Причина: vendor tree ссылается на `hardware/xiaomi`, но этот репозиторий не входил в локальный manifest.

Решение: добавить и закрепить `LineageOS/android_hardware_xiaomi` в `hardware/xiaomi`.

## 2. Устаревшее имя memtrack-модуля

Следующий отказ Kati:

```text
lineage_fleur.mk includes non-existent modules in PRODUCT_PACKAGES:
android.hardware.memtrack-service.mediatek-mali
```

Причина: device tree ожидал старое имя модуля, а текущая ветка MediaTek экспортирует `android.hardware.memtrack-service.mediatek`.

Решение: патч `0001-fleur-use-reworked-mediatek-memtrack-module.patch`.

## 3. Дублирование типа SELinux

Полная компиляция дошла до 63%, выполнила 132 377 из 208 262 действий и через 2:05:08 остановилась:

```text
device/xiaomi/fleur/sepolicy/vendor/property.te:4:
ERROR 'Duplicate declaration of type'
type vendor_dynamic_sensor_prop, property_type, ...;
```

Причина: тип `vendor_dynamic_sensor_prop` уже объявлен в общей MediaTek policy.

Решение: удалить локальное повторное объявление патчем `0002-fleur-drop-duplicate-dynamic-sensor-property.patch`.

## 4. Дублирование Mali `genfscon`

Инкрементальная пересборка сохранила уже созданные объекты, но выявила следующий конфликт:

```text
duplicate entry for genfs entry
(sysfs, /devices/platform/13000000.mali/dvfs_period)
```

Причина: три пути Mali уже получили метки из общей policy.

Решение: убрать локальные повторения патчем `0003-fleur-drop-duplicate-mali-genfs-labels.patch`.

## 5. Повторный `vendor.dynamic_sensor.`

Тест `odm_property_contexts_test` обнаружил дублирующийся префикс:

```text
vendor.dynamic_sensor.
```

Решение: удалить локальную запись патчем `0004-fleur-drop-duplicate-dynamic-sensor-context.patch`.

## 6. Повторный `ro.vendor.vt.`

Следующая инкрементальная проверка остановилась на:

```text
ro.vendor.vt.
```

Причина та же: контекст уже предоставляется общей MediaTek policy.

Решение: патч `0005-fleur-use-common-mediatek-vt-context.patch`.

## 7. Успешные проходы

После применения пяти патчей:

| Цель | Результат | Время последнего прохода |
| --- | --- | ---: |
| Recovery OTA | успешно | 12 мин 54 с |
| `updatepackage` | успешно | 11 мин 01 с |
| `superimage` | успешно | 2 мин 11 с |

Короткое время последних проходов — результат инкрементальной сборки. Более двух часов уже выполненной компиляции не удалялись: Ninja пересобрал только зависимости изменённых входных файлов.

## 8. Download-XML SP Flash Tool V6

Первый SPFT-пакет содержал scatter XML, но прямой выбор `MT6781_Android_scatter.xml` приводил к сообщению:

```text
Android_scatter.xml is invalid.
Please select the ./download_agent/flash.xml in the load.
```

Исправление: добавить из официального fleur fastboot-пакета:

- `images/download_agent/flash.xml`;
- `images/download_agent/flash.xsd`;
- `images/download_agent/DA_BR.bin`.

В поле **Download-XML** выбирается именно `images/download_agent/flash.xml`. Поле **Authentication File** остаётся пустым. После исправления оператор подтвердил загрузку пакета, прошивку и запуск системы.

## Выводы

1. Ошибка, найденная поздно, не требует очистки `out`: сначала исправляется причинный входной файл, затем запускается инкрементальная сборка.
2. Device tree нельзя оценивать отдельно от общей policy соответствующей ветки Android.
3. Дублирование SELinux обычно означает, что локальное решение уже было перенесено в общий слой.
4. Успешная компиляция не заменяет проверку структуры ZIP, firmware и физическую установку.

## Продолжение: аппаратный bring-up 28–29 августа

После первой загрузки стало ясно, что состояние тестового аппарата нельзя смешивать с качеством ROM. Ранее выполненный SPFT `Format All` уничтожил уникальные modem/NVRAM данные. Отсутствие Baseband/IMEI одинаково воспроизводилось в LineageOS и ранее рабочем crDroid. Смена modem P76/P89 не помогла; CCCI указывал на `nvram_main.c`.

Инженерная `FACTORY-FLEUR-0126_11.0` и DFT `IMEI Repair` вернули работу модема. META-переход оставался нестабильным и не дал надёжно повторяемого `Store IMEI in NVRAM`. Подробная обезличенная последовательность находится в [[главе NVRAM|16-Radio-NVRAM-and-META]].

## Продолжение: MDPM/CFI bootfreeze

Повторяемый bootfreeze был локализован до несовпадения function pointer signature в MT6781 MDPM. Патч исправил типы callback и сохранил CFI/LTO. Исправленный boot проверен на устройстве и связан с target-files через provenance. Это шестой device patch плюс отдельный kernel patch, а не причина отключать CFI.

## Продолжение: post-build signing

Три итерации показали три разных уровня отказа:

| Build ID | Результат | Причина/статус |
| --- | --- | --- |
| `20260829T094845Z` | Android загрузился, SystemUI/telephony сломаны | stale test platform cert в SELinux `mac_permissions.xml` |
| `20260829T145842Z` | Recovery отклонил до payload | duplicate `/proc/.../releasekey.x509.pem` во вложенном `otacerts.zip` |
| `20260829T154618Z` | signing и ручная trust-проверка прошли | полный verifier остановлен заполнением tmpfs `/tmp`; установки не было |

Ни один из этих signed ZIP не имеет статуса готового install-verified релиза. Подробности и acceptance gate: [[Post-build signing|18-Post-Build-Signing]].

## Исправление прежнего вывода

Таблица успешных проходов выше относится к **unsigned** build artifacts от 28 августа. Она не доказывает пригодность последующих post-build signed пакетов. Статус должен привязываться к точному build ID и SHA-256.
