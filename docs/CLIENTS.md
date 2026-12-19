# Клиентские приложения

[English](en/CLIENTS.md) · Русский

Клиенты WireGuard и AmneziaWG ставятся отдельно от панели. Раздел «Файлы» в
панели собирает официальные ссылки по платформам; эта страница повторяет
матрицу и добавляет порядок подключения. Ссылки проверены 2026-12-01: все
отвечают 200 и ведут на сайт производителя, в его магазин или в его GitHub.

Панель не хранит установщики клиентов. Файлы, загруженные администратором в
каталог артефактов, к клиентским приложениям не относятся.

## Матрица платформ

| Протокол | Платформа | Клиент | Откуда |
| --- | --- | --- | --- |
| WireGuard | Windows | WireGuard: установщик `.exe` или MSI | wireguard.com |
| WireGuard | macOS | WireGuard из App Store | wireguard.com |
| WireGuard | Android | WireGuard из Google Play или APK | wireguard.com |
| WireGuard | iOS | WireGuard из App Store | wireguard.com |
| WireGuard | Linux | пакеты `wireguard` и `wireguard-tools` | дистрибутив |
| AmneziaWG | Windows | AmneziaWG, GitHub Releases | docs.amnezia.org |
| AmneziaWG | Android | AmneziaWG из Google Play | docs.amnezia.org |
| AmneziaWG | iOS и macOS | AmneziaWG из App Store | docs.amnezia.org |
| AmneziaWG | Linux | отдельного клиента нет | docs.amnezia.org |
| Amnezia JSON | Windows, macOS, Linux, Android, iOS | AmneziaVPN 5.x | amnezia.org |

## WireGuard

1. Установите приложение WireGuard для своей ОС. На Linux поставьте пакеты
   `wireguard` и `wireguard-tools` из репозитория дистрибутива: отдельного
   официального GUI нет.
2. В панели откройте пир и выгрузите `.conf` или QR-код.
3. Импортируйте файл в приложение или отсканируйте QR-код.
4. Включите туннель. Handshake виден в приложении; на Linux — `wg show`.

## AmneziaWG

1. Установите клиент AmneziaWG для Windows, Android или iOS и macOS. Для Linux
   отдельного официального клиента нет: в документации описан `amneziawg-go`;
   также можно использовать AmneziaVPN, если он поддерживает AmneziaWG на
   вашей системе.
2. В панели выгрузите `.conf` для AmneziaWG-интерфейса.
3. Импортируйте файл в клиент AmneziaWG.
4. Если панель выдала Amnezia JSON, откройте его в AmneziaVPN 5.x.

Сборки AmneziaWG для Windows 7 и 8 делает сообщество. Официальными они не
являются, поэтому в панели их нет.

## Форматы конфигураций

| Файл | Куда импортируется |
| --- | --- |
| `.conf` WireGuard | только клиент WireGuard |
| `.conf` AmneziaWG | только клиент AmneziaWG |
| Amnezia JSON | только AmneziaVPN 5.x |

`.conf` одного протокола не импортируется в клиент другого: у AmneziaWG свои
параметры обфускации и свой заголовок пакета. JSON — контейнер AmneziaVPN с
настройками контейнера, а не конфигурация WireGuard.

## Источники

Проверено 2026-12-01.

WireGuard:

- установка для всех платформ: <https://www.wireguard.com/install/>
- установщик Windows: <https://download.wireguard.com/windows-client/wireguard-installer.exe>
- MSI-сборки: <https://download.wireguard.com/windows-client/>
- macOS, App Store: <https://itunes.apple.com/us/app/wireguard/id1451685025>
- Android, Google Play: <https://play.google.com/store/apps/details?id=com.wireguard.android>
- Android, APK: <https://download.wireguard.com/android-client/>
- iOS, App Store: <https://itunes.apple.com/us/app/wireguard/id1441195209>

AmneziaWG:

- документация: <https://docs.amnezia.org/documentation/amnezia-wg/>
- Windows, GitHub Releases: <https://github.com/amnezia-vpn/amneziawg-windows-client/releases/latest>
- Android, Google Play: <https://play.google.com/store/apps/details?id=org.amnezia.awg>
- iOS и macOS, App Store: <https://apps.apple.com/app/amneziawg/id6478942365>

AmneziaVPN:

- загрузка: <https://amnezia.org/downloads>
- релизы: <https://github.com/amnezia-vpn/amnezia-client/releases>
