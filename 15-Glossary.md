# Термины

| Термин | Значение |
| --- | --- |
| A/B, Virtual A/B | Схема бесшовного обновления со слотами и динамическими разделами; актуальные логические разделы находятся внутри `super`. |
| Android platform | Основная исходная платформа Android/LineageOS: framework, system services, приложения и build system. |
| AVB | Android Verified Boot; цепочка проверки `vbmeta`, `vbmeta_system`, `vbmeta_vendor` и связанных разделов. |
| boot image | Образ ядра и ramdisk, используемый при загрузке устройства. |
| build-verified | Артефакт собран и прошёл статические проверки, но ещё не обязательно устанавливался. |
| `ccache` | Кеш результатов компиляции C/C++; ускоряет повторные сборки, но не заменяет Ninja dependency graph. |
| device tree | Описание конкретного устройства: продукты, разделы, свойства, overlays, init, permissions и ссылки на HAL. |
| Download Agent | Бинарный компонент SP Flash Tool для общения с MediaTek BootROM/preloader. Это не Authentication File. |
| Download-XML | Входной XML SP Flash Tool V6. В этом проекте это `images/download_agent/flash.xml`, который ссылается на DA и scatter XML. |
| fastboot | Протокол загрузчика для чтения состояния и записи поддерживаемых разделов. |
| firmware | Низкоуровневые образы модема, DSP, trust zone, загрузчиков и контроллеров; они не компилируются из LineageOS platform. |
| HAL | Hardware Abstraction Layer — интерфейс между Android framework и аппаратной реализацией. |
| install-verified | Пакет физически установлен, устройство дошло до запуска системы. |
| Kati | Компонент Android build system, преобразующий Android Makefiles в граф сборки Ninja. |
| Ninja | Исполнитель графа сборки; пересобирает только цели, чьи входы изменились. |
| OTA ZIP | Устанавливаемый пакет обновления с metadata, updater logic и `payload.bin`. |
| payload | Контейнер OTA, содержащий операции и данные для целевых разделов. |
| provenance | Проверяемая запись происхождения исходников и бинарных firmware: URL, ветка, commit, файл и SHA-256. |
| Recovery | Отдельная среда обслуживания, способная применять OTA, выполнять wipe и другие сервисные операции. |
| resolved manifest | Снимок всех фактически синхронизированных Git-репозиториев с точными SHA. |
| scatter | Описание MediaTek partition layout с адресами, размерами и сопоставлением файлов разделам. |
| SELinux policy | Правила типов, контекстов и разрешений доступа процессов Android. |
| Soong | Основная Android build system, читающая `Android.bp` и формирующая часть графа Ninja. |
| SP Flash Tool | Низкоуровневый инструмент MediaTek. Неправильный scatter или режим форматирования может повредить служебные разделы. |
| `super.img` | Физический контейнер динамических разделов (`system`, `vendor`, `product`, `odm` и другие). |
| updatepackage | Цель Android build system, создающая `lineage_fleur-img.zip` для `fastboot update`. |
| vendor tree | Набор proprietary blobs, конфигураций и Soong-описаний для конкретного устройства. |
| WSL2 | Виртуализированная Linux-среда Windows; Android tree следует хранить в Linux ext4, а не на `/mnt/c` или `/mnt/d`. |
