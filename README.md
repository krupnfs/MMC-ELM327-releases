![GitHub Downloads (specific asset, all releases)](https://img.shields.io/github/downloads/krupnfs/MMC-ELM327-releases/MmcElmReader.apk)


# MMC ELM Reader

Android-приложение для чтения и записи кодировок электронных блоков автомобилей Mitsubishi с помощью обычного Bluetooth-адаптера ELM327.

> **Примечание:** Приложение не является официальным инструментом Mitsubishi. Программы нет в Google Play и RuStore — актуальные сборки распространяются в виде APK-файлов в этом репозитории.

## Что умеет программа

* **Кодирование блоков:** чтение и запись варианта ETACS, пользовательской кодировки (Custom) и кодировки двигателя, а также работа с ранее сохранёнными файлами `.kon` и `.cuf`.
* **Два режима работы:** режим новичка с понятными названиями функций и опытный режим с полными таблицами параметров.
* **Диагностика:** чтение и стирание кодов неисправностей (ошибок).
* **Сервисные функции:** чтение текущего пробега, угла руля и состояния индикатора ремня, калибровка датчика угла поворота руля (SAS) и G-сенсора, настройка межсервисного интервала, работа с VIN, сброс счётчика деградации масла CVT, настройка индикатора ремня безопасности, просмотр показаний датчиков климата и тесты приборной панели.

*(Функции смены PIN-кода иммобилайзера и генератора ключей в программе отсутствуют).*

## Поддерживаемые автомобили

Карты кодировок доступны для следующих семейств блоков:
* Lancer X / Outlander XL
* ASX / Outlander / Delica D:5
* Outlander / Outlander PHEV
* ASX 2017–2020

## Требования и подключение

* **Система:** Android 5.0 и выше.
* **Адаптер:** классический Bluetooth ELM327. Программа сама выполняет поиск адаптера и запускает стандартное сопряжение Android (обычно система запрашивает PIN-код `1234` или `0000`).
* **Разрешения:** на Android 6–11 для поиска Bluetooth-устройств программе требуется доступ к геолокации, на Android 12 и новее — разрешение на поиск устройств поблизости.
* **Язык интерфейса:** русский (по умолчанию) и английский.

## Что находится в репозитории

В этом репозитории размещаются только готовые сборки программы (исходный код здесь не публикуется):
* В корне репозитория находится файл `version.json`, содержащий номер актуальной версии и прямую ссылку на скачивание APK.
* В разделе **Releases** выложен сам установочный файл `MmcElmReader.apk` (текущая версия — **0.218**).

## Установка и обновление

1. Перейдите в раздел **Releases** этого репозитория (или воспользуйтесь прямой ссылкой на `MmcElmReader.apk` из файла `version.json`) и скачайте файл сборки на телефон.
2. Откройте скачанный APK-файл и при запросе системы разрешите установку приложений из этого источника (браузера или файлового менеджера).
3. **Дальнейшие обновления:** новые версии устанавливаются поверх уже имеющейся программы без её удаления. Приложение раз в сутки само проверяет `version.json` на наличие обновлений и предлагает скачать свежую версию (проверить вручную можно кнопкой **«Проверить обновления»** в настройках интерфейса рядом с выбором языка и темы). Скачивание начинается только после вашего подтверждения, финальное нажатие «Установить» остаётся за вами.

---

# MMC ELM Reader (English)

An Android application for reading and writing electronic control unit (ECU) coding for Mitsubishi vehicles using a standard Bluetooth ELM327 adapter.

> **Note:** This application is not an official Mitsubishi tool. It is not available on Google Play or RuStore — current builds are distributed as APK files in this repository.

## Features

* **ECU Coding:** read and write ETACS variant coding, custom coding, and engine coding, as well as open and edit previously saved `.kon` and `.cuf` files.
* **Two Operation Modes:** a beginner mode with clear feature descriptions and an expert mode with full parameter tables.
* **Diagnostics:** read and clear diagnostic trouble codes (DTCs).
* **Service Functions:** current mileage, steering angle and seatbelt indicator state, steering angle sensor (SAS) calibration, G-sensor calibration, service reminder interval setup, VIN operations, CVT oil degradation counter reset, seatbelt indicator settings, climate sensor readings, and instrument cluster tests.

*(Immobilizer PIN change and key generator functions are not included in the application).*

## Supported Vehicles

Coding maps are available for the following ECU families:
* Lancer X / Outlander XL
* ASX / Outlander / Delica D:5
* Outlander / Outlander PHEV
* ASX 2017–2020

## Requirements and Connection

* **OS:** Android 5.0 and higher.
* **Adapter:** classic Bluetooth ELM327. The app searches for the adapter and initiates standard Android pairing (the system usually prompts for PIN `1234` or `0000`).
* **Permissions:** on Android 6–11, location access is required to scan for Bluetooth devices; on Android 12 and newer, the Nearby Devices permission is required.
* **Interface Language:** Russian (default) and English.

## Repository Contents

This repository hosts only compiled builds of the application (source code is not published here):
* The repository root contains `version.json` with the current version number and a direct download link for the APK.
* The **Releases** section contains the `MmcElmReader.apk` installer file (current version — **0.218**).

## Installation and Updates

1. Go to the **Releases** section of this repository (or use the direct link to `MmcElmReader.apk` from `version.json`) and download the build to your phone.
2. Open the downloaded APK file and allow installation from this source (browser or file manager) when prompted by Android.
3. **Future Updates:** new versions install directly over the existing app without uninstalling it. Once a day, the app automatically checks `version.json` for updates and offers to download a newer build (you can also check manually via the **"Check for updates"** button in the interface settings, next to language and theme options). Downloading starts only after your confirmation, and the final "Install" tap remains up to you.
