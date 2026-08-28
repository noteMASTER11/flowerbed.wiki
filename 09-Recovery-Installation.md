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
6. Перезагрузиться в систему. Первый запуск может быть заметно дольше обычного.

Показатель ADB sideload около 47% на компьютере не обязательно означает ошибку: Recovery может продолжать распаковку и применение payload. Ориентируйтесь на итог Recovery и exit status.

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
