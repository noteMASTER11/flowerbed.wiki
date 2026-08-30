# Post-build signing LineageOS 23.2

## Цель

Исходная `userdebug`-сборка использовала AOSP/Lineage test keys. Выбран post-build signing: Android компилируется один раз, затем проверенный `target_files.zip` переподписывается собственным защищённым keyset. Это не требует полной перекомпиляции.

## Identity устройства

Codename и build target остаются `fleur` / `lineage_fleur-userdebug`. Patch `0006-fleur-expose-sku-market-names.patch` меняет только market-facing свойства SKU:

| SKU | Brand/model |
| --- | --- |
| `fleur`, `miel` | Redmi / Redmi Note 11S |
| `fleurp`, `mielp` | POCO / POCO M4 Pro |

Partition names, AVB identity и OTA `pre-device` не переименовываются.

## Поток артефактов

```text
исправленные исходники
  → incremental target-files
  → immutable build provenance
  → protected release keyset
  → sign_target_files_apks
  → ota_from_target_files
  → img_from_target_files
  → verify_signed_release.py
```

Private keys хранятся вне Git и Android tree. В публичный bundle входят только сертификаты/AVB public keys, sanitized report и SHA256SUMS.

## Почему обычной переподписи APK недостаточно

Platform certificate участвует не только в APK signature. Его fingerprint встроен в SELinux `mac_permissions.xml`, который назначает privileged packages доменам. После смены platform key эти policy documents должны быть переписаны согласованно.

### Дефект `20260829T094845Z`

Первый signed OTA установился и загрузил Android, но:

- SystemUI циклически падал;
- отсутствовали `phone`, `isub`, `iphonesubinfo`;
- `gsm.version.baseband` оставался пустым;
- SystemUI работал в `u:r:priv_app`, а не в ожидаемом platform domain;
- AVC запрещал запись `debug.tracing.desktop_mode_visible_tasks`.

APK SystemUI/TeleService уже имели новый platform cert, а `plat_mac_permissions.xml`/vendor policy всё ещё содержали AOSP test platform certificate. Временный запуск SELinux permissive вернул SystemUI, телефонные services и Baseband P89. Это подтвердило причинность.

Исправление переписывает точную fleur-топологию пяти policy documents и после signer побайтно сравнивает их с подготовленным target-files до создания OTA.

## Вложенный `otacerts.zip`

### Дефект `20260829T145842Z`

Следующий набор прошёл ранний verifier, но Recovery отклонил sideload до записи payload:

```text
Found duplicate entry proc/.../fd/.../releasekey.x509.pem
Failed to open /system/etc/security/otacerts.zip: Duplicate entries in archive
kDownloadMetadataSignatureVerificationError (25)
```

Причина: штатный `testkey` и Lineage `extra_recovery_keys` оба отображались на один descriptor-backed `releasekey`. AOSP `WriteOtacerts` сохранял literal key path как имя ZIP member, поэтому recovery-архив получал два одинаковых имени.

### Канонизация

Commit `065fcac`:

- очищает из подготовленного target-files redundant `extra_ota_keys`/`extra_recovery_keys`;
- оставляет пустой `META/otakeys.txt`, чтобы AOSP использовал default release key;
- запускает signer из descriptor-backed key directory с относительным `-d .`;
- использует `./releasekey`, не раскрывая постоянный путь keyset;
- до OTA требует ровно по одному regular outer member в BOOT и SYSTEM;
- внутри каждого требует ровно один regular `releasekey.x509.pem` с точными байтами release certificate;
- verifier повторяет эти проверки независимо.

Регрессионный набор после исправления: 206/206 unit tests, `git diff --check` без ошибок, независимый code review без Critical/Important/Minor замечаний.

## Состояние последнего набора

`20260829T154618Z` был успешно создан. Ручная проверка показала в обеих копиях:

```text
outer_count=1
member=releasekey.x509.pem
duplicates=[]
certificate_sha256=cfb463739f949f114a9adc321b4dfa69c828ddbc992d0fdebc750eaac6bb4d2e
```

`sha256sum -c SHA256SUMS` прошёл для target-files, OTA, fastboot ZIP, public keys и report. Полный verifier затем завершился `OSError: [Errno 28] No space left on device`, потому что использовал 9,8-ГБ tmpfs `/tmp` для крупных AVB images. После исключения verifier временные файлы автоматически удалились.

Работа была остановлена до повторного запуска с большим `TMPDIR` и до установки на телефон. Поэтому `20260829T154618Z` нельзя называть build-verified или install-verified signed release.

## Обязательный acceptance gate

1. Запустить verifier с `TMPDIR` на ext4-разделе, где свободно не менее 20–30 ГБ.
2. Получить exit code 0 и `status: pass` в новом report.
3. Проверить `unzip -t` и SHA-256 экспортированных копий.
4. Выполнить Recovery sideload и получить status 0 без metadata signature errors.
5. Загрузиться в SELinux Enforcing.
6. Проверить SystemUI, phone services, Baseband, Wi-Fi/Bluetooth/camera и повторную загрузку.
7. Только после этого помечать ZIP как install-verified; полноценный `device-tested` требует всей матрицы.

## Какие пакеты не использовать

| Build ID | Статус |
| --- | --- |
| `20260829T094845Z` | дефект SELinux signer mapping; не прошивать |
| `20260829T145842Z` | duplicate entry в recovery `otacerts.zip`; не прошивать |
| `20260829T154618Z` | исправлен `otacerts`, но полный verifier/установка не завершены; не публиковать как релиз |
