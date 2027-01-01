---
title: "Встановлення"
description: "Встановіть Tactility на пристрій ESP32 за допомогою вебінсталятора, прошийте випуск вручну або запустіть систему на комп’ютері з Linux чи macOS."
options:
  - title: Вебінсталятор
    text: Встановіть Tactility прямо з браузера. Додаткові інструменти не потрібні.
    label: Відкрити вебінсталятор
    url: https://install.tactilityproject.org/?lang=uk
    primary: true
  - title: Випуски
    text: Завантажте прошивку для свого пристрою та прошийте його самостійно, як описано нижче.
    label: Завантажити випуск
    url: https://github.com/ByteWelder/Tactility/releases
  - title: Комп’ютер
    text: Запустіть Tactility на Raspberry Pi чи іншому 64-розрядному комп’ютері з Linux або спробуйте його в симуляторі на Linux чи macOS.
    label: Завантажити для комп’ютера
    url: https://docs.tactilityproject.org/main/user-guide/linux-desktop/
---

## Прошивання вручну {#manual-flashing}

Завантаживши випуск, переконайтеся, що у вас встановлено [esptool](https://docs.espressif.com/projects/esptool/en/latest/esp32/installation.html).

Запустіть скрипт прошивання:

:::: tabs

::: tab Linux / macOS

Прошийте свій послідовний пристрій (часто це `ttyACM0` або `ttyUSB0`):

```bash
./flash.sh /dev/ttyACM0
```

Усунення проблем:

- Якщо з’являється помилка на зразок 'function: not found', перевірте, чи `bash` не є псевдонімом іншої оболонки без підтримки функцій (наприклад, dash). Якщо так, змініть псевдонім, щоб він указував на справжній bash, або запустіть наведену вище команду з абсолютним шляхом до bash (наприклад, `/usr/bin/bash ./flash /dev/ttyACM0`).
- Якщо з’являється помилка на зразок 'No such file or directory [...] stub_flasher_32s3.json', видаліть esptool і встановіть його знову через pip/pip3. Деякі менеджери пакетів (наприклад, apt) [не мають найновіших двійкових файлів](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1043168) для S3.

:::

::: tab Windows

Прошийте пристрій, указавши порт `COM`:

```powershell
flash.ps COM3
```

:::

::::

## Комп’ютер і симулятор {#desktop-and-simulator}

Tactility також працює на комп’ютерах, без пристрою ESP32:

- [Linux Desktop](https://docs.tactilityproject.org/main/user-guide/linux-desktop/): Tactility на Raspberry Pi (64-розрядна ОС) або іншому 64-розрядному комп’ютері з Linux — у вікні, на весь екран або як єдина програма на екрані. Використовує Wi-Fi, Bluetooth, акумулятор і GPIO комп’ютера.
- [Симулятор](https://docs.tactilityproject.org/main/os-development/simulator/): спробуйте Tactility та його застосунки на Linux або macOS з імітованим обладнанням.

Файли для завантаження є на цих сторінках (англійською).

## Збірки для розробки {#development-builds}

Деякі збірки можна знайти на GitHub, якщо ви ввійшли в обліковий запис, але вони доступні лише кілька днів або тижнів після створення:
- [Збірки прошивки](https://github.com/TactilityProject/Tactility/actions/workflows/build.yml)
- [Збірки SDK](https://github.com/ByteWelder/Tactility/actions/workflows/build-sdk.yml)

(ZIP-файли розташовані в самому низу сторінки.)
