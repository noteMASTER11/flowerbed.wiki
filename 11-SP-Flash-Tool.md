# SP Flash Tool V6

## Назначение пакета

SPFT-пакет создаётся отдельно от штатного LineageOS build. Он объединяет `boot`, `dtbo`, `vbmeta*`, цельный sparse `super.img`, закреплённый firmware и адаптированный официальный MT6781 Download-XML.

## Сначала собрать super.img

```bash
cd ~/android/lineage-23.2
source build/envsetup.sh
breakfast fleur
m superimage -j8
```

## Создать пакет

```bash
cd ~/src/flowerbed
python3 scripts/ubuntu/package_spft.py \
  --scatter-xml /mnt/c/fleur_ru_global_images_V14.0.6.0.TKERUXM_13.0/images/MT6781_Android_scatter.xml \
  --product-out ~/android/lineage-23.2/out/target/product/fleur \
  --firmware-dir ~/android/lineage-23.2/vendor/xiaomi/fleur/radio \
  --firmware-manifest sources/firmware.json \
  --download-agent-dir /mnt/c/fleur_ru_global_images_V14.0.6.0.TKERUXM_13.0/images/download_agent \
  --output-dir /mnt/c/output \
  --name lineage-23.2-UNOFFICIAL-fleur-spft-reference
```

## Какой XML выбирать

В SP Flash Tool V6 в поле **Download-XML** выбирается:

```text
images/download_agent/flash.xml
```

Не выбирайте напрямую `MT6781_Android_scatter.xml`. `flash.xml` — V6-обёртка, которая ссылается на:

```xml
<dagent>DA_BR.bin</dagent>
<scatter>../MT6781_Android_scatter.xml</scatter>
```

Поле **Authentication File** оставляется пустым. `DA_BR.bin` — download agent, а не authentication-файл.

## Настройки и прошивка

1. Режим: **Download Only**.
2. Убедиться, что отображаются project `fleur` и platform `MT6781`.
3. Проверить, что `preloader`, `preloader_backup`, `cust`, `rescue`, `userdata` и B-slot не отмечены.
4. Нажать **Download**.
5. Подключить выключенный телефон согласно выбранному BROM battery mode.
6. Дождаться успешного завершения, не отключая кабель.

Пакет ориентирован на A-slot. Перед использованием следует знать текущий активный slot и иметь возможность переключить его через fastboot при необходимости.

## Чего не делать

- не использовать **Format All + Download**;
- не включать preloader вручную;
- не подставлять `preloader_raw.img` вместо `preloader_fleur.bin`;
- не добавлять userdata из официальной ROM;
- не смешивать `super.img`, boot и vbmeta из разных сборок.

Пользователь проекта подтвердил успешную загрузку исправленного Download-XML, прошивку и запуск системы на `fleur`.
