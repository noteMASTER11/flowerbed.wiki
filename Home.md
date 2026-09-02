# LineageOS 23.2 для Redmi Note 11S / POCO M4 Pro (`fleur`)

Эта Wiki описывает полный воспроизводимый цикл самостоятельной сборки неофициальной LineageOS 23.2 (Android 16) для:

- Xiaomi Redmi Note 11S 4G;
- POCO M4 Pro 4G;
- общего кодового имени устройства `fleur`.

Redmi Note 11S 5G к проекту не относится.

## Текущий статус

- исходники синхронизируются по зафиксированным ревизиям;
- сборка `lineage_fleur-userdebug` завершается успешно;
- Recovery OTA содержит `payload.bin` и 11 закреплённых firmware-разделов;
- создан штатный fastboot update ZIP;
- создан пакет SP Flash Tool V6 с Download-XML;
- исходная **unsigned** сборка от 28 августа 2026 года устанавливалась и загружалась на тестовом `fleur`;
- исправлен причинный дефект ядра MT6781, вызывавший bootfreeze при включённом CFI;
- на инженерной прошивке восстановлена работа модема после ранее выполненного `Format All` и повреждения уникальных NVRAM/NVDATA-данных;
- инженерная `FACTORY-FLEUR-0126_11.0` адаптирована как управляемая лабораторная daily-use система; комплектный P21 Baseband, IMEI и GNSS подтверждены на устройстве;
- реализована post-build подпись собственным release-keyset, но подписанный Recovery OTA пока **не получил статус install-verified**.

Два ранних подписанных пакета признаны дефектными и не должны прошиваться:

- `20260829T094845Z`: APK/APEX были переподписаны, но SELinux `mac_permissions.xml` сохранял старый platform-сертификат; это ломало домены SystemUI и телефонии;
- `20260829T145842Z`: статическая проверка прошла, однако Recovery отклонил OTA из-за дублированной записи внутри `otacerts.zip`.

Пакет `20260829T154618Z` уже содержит канонический `releasekey.x509.pem` без дублей. Его полный верификатор был прерван заполнением 9,8-ГБ tmpfs `/tmp`, после чего работа остановлена. Этот пакет не проверялся установкой и не считается готовым релизом.

Полная матрица проверки камеры, IMS, NFC, датчиков и длительной стабильности публичными логами не зафиксирована. Поэтому здесь отдельно различаются уровни «собралось», «установилось» и «полностью протестировано».

## Быстрый маршрут

1. [[Понять устройство Android-сборки|02-Android-Build-Theory]].
2. [[Подготовить WSL2 и Ubuntu|04-WSL2-Environment]].
3. [[Синхронизировать закреплённые исходники|05-Sync-and-Patches]].
4. [[Собрать Recovery OTA|06-Build-OTA]].
5. [[Проверить ZIP и firmware|08-Artifact-Verification]].
6. Выбрать способ установки:
   - [[Recovery / TWRP|09-Recovery-Installation]];
   - [[fastboot update ZIP|10-Fastboot-Package]];
   - [[SP Flash Tool V6|11-SP-Flash-Tool]].
7. Для истории аппаратной диагностики и подписания прочитать:
   - [[Радиомодуль, IMEI и NVRAM|16-Radio-NVRAM-and-META]];
   - [[Ядро, CFI и bootfreeze|17-Kernel-CFI-and-Boot]];
   - [[Post-build signing|18-Post-Build-Signing]];
   - [[Журнал 28–29 августа 2026|19-Lab-Journal-2026-08-28-29]];
   - [[Инженерная ROM для повседневного использования|20-Engineering-ROM-Daily-Use]].

## Главный принцип

Сборка Android — это не один репозиторий и не один `make`. Результат формируется из платформы LineageOS, device tree, vendor tree, ядра, аппаратных HAL, SELinux policy и firmware. Совместимость определяется конкретным сочетанием их ревизий. Поэтому проект фиксирует SHA каждого device-specific репозитория, применяет небольшой набор воспроизводимых патчей и проверяет готовые бинарные артефакты.

## Репозитории проекта

- Основной: [noteMASTER11/flowerbed](https://github.com/noteMASTER11/flowerbed)
- Device tree: [mt6781-devs/android_device_xiaomi_fleur](https://github.com/mt6781-devs/android_device_xiaomi_fleur)
- Kernel: [mt6781-devs/android_kernel_xiaomi_mt6781](https://github.com/mt6781-devs/android_kernel_xiaomi_mt6781)
- Vendor: [z3rh0/proprietary_vendor_xiaomi_fleur](https://github.com/z3rh0/proprietary_vendor_xiaomi_fleur)

Отчёты исходной unsigned-сборки от 28 августа 2026 года:

- [артефакты, размеры и SHA-256](https://github.com/noteMASTER11/flowerbed/blob/main/reports/build-report.md);
- [подтверждённый уровень физической проверки](https://github.com/noteMASTER11/flowerbed/blob/main/reports/device-validation.md).

## Предупреждение

Разблокировка загрузчика, форматирование `userdata` и запись разделов удаляют данные и могут вывести устройство из строя. Всегда проверяйте кодовое имя `fleur`, хеши артефактов, резервные копии и возможность возврата на официальную прошивку. Никогда не используйте в SP Flash Tool режим **Format All + Download** для обычной установки этой сборки: на тестовом аппарате именно прежний `Format All` уничтожил уникальные данные модема и потребовал отдельного восстановления NVRAM/NVDATA.
