# SportInfo Controller

Контроллер передаёт данные хоккейного матча от DIAN (TCP или RS-232) и PALAMI (UDP или TCP) в SportInfoHK. Сервер SportInfoHK и программа матч-контроллера устанавливаются отдельно.

## Скачать последнюю версию

| Система | x86-64 (Intel и AMD) | ARM64 |
| --- | --- | --- |
| Windows 10 и 11 | [Скачать MSI](https://github.com/burdin-an/SportInfoController-Releases/releases/latest/download/SportInfoController-windows-amd64.msi) | — |
| Debian | [Скачать DEB](https://github.com/burdin-an/SportInfoController-Releases/releases/latest/download/SportInfoController-linux-amd64.deb) | [Скачать DEB](https://github.com/burdin-an/SportInfoController-Releases/releases/latest/download/SportInfoController-linux-arm64.deb) |
| Fedora | [Скачать RPM](https://github.com/burdin-an/SportInfoController-Releases/releases/latest/download/SportInfoController-linux-amd64.rpm) | [Скачать RPM](https://github.com/burdin-an/SportInfoController-Releases/releases/latest/download/SportInfoController-linux-arm64.rpm) |

[Контрольные суммы SHA-256](https://github.com/burdin-an/SportInfoController-Releases/releases/latest/download/SHA256SUMS) · [Все версии и история изменений](https://github.com/burdin-an/SportInfoController-Releases/releases)

Архивы **Source code** содержат только документацию. Для установки выберите пакет из таблицы.

## Установка

**Windows** — запустите MSI от имени обычного пользователя. Откройте SportInfo Controller из меню «Пуск». Каталог программы — `%LOCALAPPDATA%\SportInfoController`.

**Linux** — откройте терминал в каталоге загрузки. Для ARM64 замените `amd64` на `arm64`. Выполните команду для своей системы.

Debian
```sh
sudo apt install ./SportInfoController-linux-amd64.deb
```

Fedora
```sh
sudo dnf install ./SportInfoController-linux-amd64.rpm
```

## Подключение

Для DIAN на этом же компьютере по умолчанию используется TCP, адрес `127.0.0.1` и порт `8889`. Чтобы изменить настройки, создайте `config-Controller-local.ini` рядом с программой в Windows или в `/etc/sportinfo-controller/` в Linux. Параметры этого файла имеют приоритет над стандартными.

```ini
HOCKEY_SERVER_TYPE=DIAN
CONNECTION=TCP
DIAN_HOCKEY_IP=127.0.0.1
DIAN_HOCKEY_PORT=8889
SportInfoAddress=127.0.0.1
```

Если DIAN или SportInfoHK работают на других компьютерах, укажите их адреса в `DIAN_HOCKEY_IP` и `SportInfoAddress` соответственно. Перед запуском остановите предыдущий экземпляр контроллера.

Для запуска службы Linux и включения автозапуска выполните

```sh
sudo systemctl daemon-reload
sudo systemctl enable --now sportinfo-controller
```

После запуска откройте [панель управления](http://127.0.0.1:8090) на компьютере с контроллером.
