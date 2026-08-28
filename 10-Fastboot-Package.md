# Штатный fastboot update ZIP

## Сборка

```bash
cd ~/android/lineage-23.2
source build/envsetup.sh
breakfast fleur
m updatepackage -j8
```

Результат:

```text
out/target/product/fleur/lineage_fleur-img.zip
```

## Чем он отличается от Recovery OTA

Recovery OTA содержит `payload.bin` и применяется `update_engine`. Fastboot ZIP содержит `android-info.txt`, `fastboot-info.txt`, загрузочные образы, logical partition images, `super_empty.img` и firmware. Современный `fastboot update` читает `fastboot-info.txt`, создаёт/обновляет super metadata и записывает logical partitions.

В проверенном пакете `android-info.txt` содержит:

```text
board=fleur
```

А `fastboot-info.txt` включает `flash boot`, `flash dtbo`, vbmeta, `reboot fastboot`, `update-super` и запись `system`, `system_ext`, `product`, `vendor`, `odm`.

## Установка

Нужен современный Android Platform Tools `fastboot` с поддержкой fastbootd и update-super.

```bash
fastboot devices
fastboot getvar product
fastboot update lineage_fleur-img.zip
```

Добавляйте `-w` только если осознанно требуется очистка userdata:

```bash
fastboot -w update lineage_fleur-img.zip
```

Не распаковывайте ZIP и не заменяйте отдельные файлы из другой сборки. Внутренние boot/vbmeta/logical images формируют согласованный набор одной упаковочной операции.

## Если update завершается ошибкой

Сохраните полный вывод, версии `fastboot --version`, результат `fastboot getvar all` с удалёнными идентификаторами и точный SHA-256 ZIP. Не переходите к ручной записи десятков разделов, пока не понятна первая ошибка.
