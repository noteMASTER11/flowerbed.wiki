# Установка через Recovery / TWRP

## До начала

- подтвердите кодовое имя `fleur`;
- разблокируйте загрузчик штатным способом Xiaomi;
- сохраните пользовательские данные и важные разделы;
- подготовьте рабочий Recovery для Android 16 / Virtual A/B;
- проверьте SHA-256 OTA ZIP;
- держите рядом официальный fastboot ROM для восстановления.

## Обычная последовательность

Конкретные названия пунктов зависят от Recovery:

1. Загрузиться в Recovery.
2. При переходе с другой базы выполнить Factory Reset или Format Data, если этого требует Recovery/ROM.
3. Выбрать **Apply update → Apply from ADB**.
4. На компьютере выполнить:

   ```bash
   adb sideload lineage-23.2-YYYYMMDD-UNOFFICIAL-fleur.zip
   ```

5. Дождаться сообщения об успешной установке в Recovery.
6. Если Recovery требует перезапустить само Recovery для продолжения установки на другом slot, разрешить этот перезапуск и снова выбрать `Apply from ADB` только для того же проверенного ZIP.
7. Перезагрузиться в систему. Первый запуск может быть заметно дольше обычного.

Показатель ADB sideload около 47% на компьютере не обязательно означает ошибку: Recovery может продолжать распаковку и применение payload. Ориентируйтесь на итог Recovery и exit status.

`Total xfer: 0.00x` вместе с немедленным возвратом в меню означает, что Recovery отклонил пакет до передачи payload. Для signed OTA от 29 августа причинной строкой было:

```text
Failed to open /system/etc/security/otacerts.zip: Duplicate entries in archive
kDownloadMetadataSignatureVerificationError (25)
```

Такой ZIP прошивать повторно бессмысленно: требуется исправить post-build signing и создать новый пакет.

## Firmware отдельно не прошивается

Все 11 закреплённых firmware partitions уже входят в `payload.bin`. Дополнительная прошивка случайного регионального firmware ZIP перед OTA меняет проверенный набор и создаёт новую комбинацию, которую проект не тестировал.

## После загрузки

Проверьте:

```bash
adb shell getprop ro.product.device
adb shell getprop ro.lineage.version
adb shell getprop sys.boot_completed
adb shell getenforce
```

Затем вручную проверьте связь, Wi-Fi, Bluetooth, камеры, звук, датчики, отпечаток, зарядку, шифрование и перезагрузку. Успешный setup wizard — это install verification, а не полная функциональная сертификация.

Для signed-сборки дополнительно проверьте `getprop ro.build.tags` (`release-keys`), `getenforce` (`Enforcing`), наличие `phone`/`isub`/`iphonesubinfo`, работу SystemUI и непустой `gsm.version.baseband`. Проверка в permissive-режиме является диагностикой, а не успешным результатом.
