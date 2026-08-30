# Проверка готовых артефактов

## Recovery OTA

Сначала соберите host-инструмент:

```bash
cd ~/android/lineage-23.2
source build/envsetup.sh
breakfast fleur
m ota_extractor -j8
```

Затем:

```bash
cd ~/src/flowerbed
OTA="$(find ~/android/lineage-23.2/out/target/product/fleur \
  -maxdepth 1 -type f -name 'lineage-23.2-*-fleur.zip' \
  -printf '%T@ %p\n' | sort -nr | head -n1 | cut -d' ' -f2-)"

python3 scripts/ubuntu/verify_artifacts.py \
  "$OTA" \
  --boot-image ~/android/lineage-23.2/out/target/product/fleur/boot.img \
  --android-top ~/android/lineage-23.2 \
  --firmware-manifest sources/firmware.json

unzip -t "$OTA"
```

Проверяются:

- целостность ZIP;
- `pre-device=fleur`;
- `ota-type=AB`;
- наличие `payload.bin` и properties;
- точная ревизия vendor tree;
- наличие всех 11 firmware partitions;
- размер, SHA-256 и нулевой padding каждого извлечённого firmware-образа.

## Fastboot ZIP

Для `lineage_fleur-img.zip` проверьте ZIP и содержимое:

```bash
unzip -t "$PRODUCT_OUT/lineage_fleur-img.zip"
unzip -p "$PRODUCT_OUT/lineage_fleur-img.zip" android-info.txt
unzip -p "$PRODUCT_OUT/lineage_fleur-img.zip" fastboot-info.txt
```

Ожидается `board=fleur`, команды `flash boot`, `update-super`, записи logical partitions и firmware-файлы с хешами из manifest.

## SPFT reference ZIP

`package_spft.py` выполняет проверку до создания архива:

- platform `MT6781`, project `fleur`;
- V6 wrapper `download_agent/flash.xml`;
- официальный `DA_BR.bin`;
- отсутствие Authentication-файла;
- существование каждого включённого image;
- размер каждого image не больше `partition_size`;
- совпадение 11 firmware-файлов с manifest;
- внутренний `SHA256SUMS` и `zipfile.testzip()`.

Никогда не проверяйте только имя ZIP. Хеш относится к конкретным байтам и должен сохраняться вместе с артефактом.

## Подписанный release

Post-build signed-набор требует более строгой проверки, чем обычный `unzip -t`. Проверяются:

- APK/APEX certificate inventory;
- AVB-цепочки `boot`, `vbmeta`, `vbmeta_system`, `vbmeta_vendor`;
- соответствие signed target-files исходному проверенному target-files;
- сохранение kernel/DTB и разрешённые изменения boot ramdisk;
- точная топология SELinux `mac_permissions.xml`;
- оба `otacerts.zip`: `BOOT/RAMDISK/system/etc/security/otacerts.zip` и `SYSTEM/etc/security/otacerts.zip`;
- в каждом вложенном архиве должна быть ровно одна обычная запись `releasekey.x509.pem`, совпадающая с опубликованным release-сертификатом;
- OTA whole-file/payload signature, fastboot images и firmware.

Проверка только внешнего ZIP недостаточна. Пакет `20260829T145842Z` проходил раннюю версию verifier, но Recovery обнаружил duplicate member во вложенном `otacerts.zip`.

Полный verifier временно распаковывает несколько крупных образов. В WSL `/tmp` может быть tmpfs размером около половины лимита RAM. Перед запуском задайте ext4-каталог с достаточным местом:

```bash
mkdir -p ~/android/lineage-23.2/out/verify-tmp
TMPDIR=~/android/lineage-23.2/out/verify-tmp \
  python3 scripts/ubuntu/verify_signed_release.py ...
```

`No space left on device` в `/tmp` — инфраструктурный отказ проверки, а не доказательство пригодности или непригодности ZIP. Пакет остаётся непроверенным до успешного повторного запуска verifier.
