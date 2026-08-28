# LineageOS 23.2 для Redmi Note 11S / POCO M4 Pro (`fleur`)

Эта Wiki описывает полный воспроизводимый цикл самостоятельной сборки неофициальной LineageOS 23.2 (Android 16) для:

- Xiaomi Redmi Note 11S 4G;
- POCO M4 Pro 4G;
- общего кодового имени устройства `fleur`.

Redmi Note 11S 5G к проекту не относится.

## Что уже подтверждено

- исходники синхронизируются по зафиксированным ревизиям;
- сборка `lineage_fleur-userdebug` завершается успешно;
- Recovery OTA содержит `payload.bin` и 11 закреплённых firmware-разделов;
- создан штатный fastboot update ZIP;
- создан пакет SP Flash Tool V6 с Download-XML;
- оператор подтвердил успешную загрузку пакета в SP Flash Tool, прошивку и запуск системы.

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

## Главный принцип

Сборка Android — это не один репозиторий и не один `make`. Результат формируется из платформы LineageOS, device tree, vendor tree, ядра, аппаратных HAL, SELinux policy и firmware. Совместимость определяется конкретным сочетанием их ревизий. Поэтому проект фиксирует SHA каждого device-specific репозитория, применяет небольшой набор воспроизводимых патчей и проверяет готовые бинарные артефакты.

## Репозитории проекта

- Основной: [noteMASTER11/flowerbed](https://github.com/noteMASTER11/flowerbed)
- Device tree: [mt6781-devs/android_device_xiaomi_fleur](https://github.com/mt6781-devs/android_device_xiaomi_fleur)
- Kernel: [mt6781-devs/android_kernel_xiaomi_mt6781](https://github.com/mt6781-devs/android_kernel_xiaomi_mt6781)
- Vendor: [z3rh0/proprietary_vendor_xiaomi_fleur](https://github.com/z3rh0/proprietary_vendor_xiaomi_fleur)

Отчёты проверенной сборки от 28 августа 2026 года:

- [артефакты, размеры и SHA-256](https://github.com/noteMASTER11/flowerbed/blob/main/reports/build-report.md);
- [подтверждённый уровень физической проверки](https://github.com/noteMASTER11/flowerbed/blob/main/reports/device-validation.md).

## Предупреждение

Разблокировка загрузчика, форматирование `userdata` и запись разделов удаляют данные и могут вывести устройство из строя. Всегда проверяйте кодовое имя `fleur`, хеши артефактов, резервные копии и возможность возврата на официальную прошивку. Никогда не используйте в SP Flash Tool режим **Format All + Download** для обычной установки этой сборки.
