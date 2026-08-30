# Радиомодуль, IMEI, NVRAM и META

Эта глава описывает диагностику тестового `fleur` после того, как на устройстве ранее был выполнен SP Flash Tool **Format All**. Значения IMEI, серийный номер, MAC-адреса и сами дампы намеренно не публикуются.

## Симптомы

- Android не показывал версию Baseband;
- IMEI не читался;
- телефонные binder services отсутствовали либо модем не завершал запуск;
- прошивка `md1img` присутствовала в разделе, но это не возвращало уникальные данные;
- kernel log содержал:

```text
MD_BOOT_HS2_FAIL!
early exception detected
filename = mcu/service/nvram/src/nvram_main.c
```

## Как отделялась проблема ROM от состояния телефона

1. Проверены свойства `gsm.version.baseband`, состояния CCCI/MD и наличие телефонных services.
2. Сравнены modem images P76 и P89; перед тестом сохранялся исходный `md1img` и SHA-256.
3. Установлен заведомо ранее рабочий `crDroidAndroid-15.0-20250527-fleur-v11.5.zip` с форматированием `/data` в ext4.
4. В crDroid сохранились отсутствие Baseband и IMEI.

Это стало ключевым причинным тестом: одинаковый отказ в двух разных Android ROM указывает не на framework LineageOS, а на общие firmware/уникальные данные устройства.

## Почему прошивка firmware не решила проблему

Были проверены:

- firmware из собранного LineageOS payload;
- Global firmware `OS1.0.9.0.TKEMIXM`;
- modem P76 из stock V14 и закреплённый P89;
- stock/vendor `ccci_mdinit`, `ccci_rpcd`, `nvram_daemon`, init rc, property/file contexts;
- NVRAM-related binaries и APDB из crDroid/stock.

Сам `md1img` загружался, но modem handshake падал в NVRAM-коде. Значит, наличие firmware-файла и даже его корректный хеш не доказывают наличие валидной per-device базы.

## Инженерная прошивка и DFT

Для сервисной диагностики использовалась инженерная factory ROM:

```text
fleur_factory_images_FACTORY-FLEUR-0126_11.0
```

Она была установлена на slot A с форматированием `/data`. В DFT Pro 8.3.0:

- BROM/MTK-порт и MT6781 определялись;
- операция `Enable Repair META` возвращала `unsupported processor: MT6781 (1156)`;
- META/VCOM-порты появлялись как COM4/COM5, но DFT периодически зависал после `Found meta port: OK` и не передавал данные;
- аппаратный testpoint/разбор корпуса сознательно исключён;
- `IMEI Repair` на инженерной ROM отработал и вернул IMEI/Baseband в систему;
- надёжное повторяемое выполнение `Store IMEI in NVRAM` через META не было подтверждено.

Записывать допустимо только исходные IMEI конкретного устройства, указанные на его маркировке/коробке. Генерация или перенос чужих идентификаторов к этой работе не относится.

## Что подтвердилось позднее

При диагностике первого signed LineageOS модем в permissive SELinux дошёл до:

```text
vendor.mtk.md1.status=ready
MOLY.LR13.R2.MP.V16.1.P89
```

Это подтвердило, что firmware и восстановленные уникальные данные уже позволяют модему запуститься. Исчезновение Baseband в той signed-сборке было вторичным эффектом неправильного SELinux certificate mapping, а не новой потерей NVRAM.

## Что хранить приватно

- полный backup `nvram`, `nvdata`, `protect1`, `protect2` и других идентификационных разделов;
- исходные IMEI и серийник;
- SHA-256 каждого приватного дампа;
- описание того, каким инструментом и с какого состояния получен backup.

Публично допустимы только обезличенные симптомы, имена разделов, версии firmware и хеши общеизвестных firmware-файлов.

## Практический вывод

При пустом Baseband проверяйте цепочку в таком порядке:

1. раздел `md1img` существует и читается;
2. CCCI обнаруживает modem и публикует причинные события;
3. `vendor.mtk.md1.status` достигает `ready`;
4. NVRAM daemon и modem database/APDB доступны;
5. IMEI читается в stock/engineering ROM;
6. только затем сравнивайте Android telephony framework и SELinux конкретной custom ROM.
