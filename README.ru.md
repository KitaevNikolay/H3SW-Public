<p align="center">
  <a href="https://slop-wars.ru/"><img src="media/logo.webp" alt="Heroes III: The Slop Wars" width="160" /></a>
</p>

<p align="center">
  HD-модпак в духе вторых Героев на современном движке VCMI 1.7.5.<br />
  <a href="https://slop-wars.ru/">Сайт</a> ·
  <a href="https://github.com/KitaevNikolay/H3SW-Public/releases/latest">Скачать</a> ·
  <a href="https://github.com/KitaevNikolay/H3SW-Public/issues/new/choose">Багтрекер</a> ·
  <a href="https://t.me/the_slop_wars">Telegram</a> ·
  <a href="https://vk.ru/the_slop_wars">ВКонтакте</a> ·
  <a href="https://boosty.to/slop_wars">Boosty</a> ·
  <a href="README.md">English version</a>
</p>

**Heroes III: The Slop Wars (H3SW)** переносит живописную фэнтезийную эстетику и фракции *Heroes of Might and Magic II* на современный открытый движок **VCMI 1.7.5**. В проект входят перерисованные HD-экраны городов, поля боя, осады и графика карты приключений, обновлённый баланс фракций, опциональные улучшения клиента (погода боя, планировщик маршрутов, плавный вход в бой, онлайн-лобби) и кроссплатформенный лаунчер для Windows и macOS.

<p align="center">
  <a href="media/h3sw-adventure.webp"><img src="media/h3sw-adventure.webp" alt="Карта приключений" width="49%" /></a>
  <a href="media/h3sw-battle.webp"><img src="media/h3sw-battle.webp" alt="Осада замка" width="49%" /></a>
  <br />
  <a href="media/h3sw-town-knight.webp"><img src="media/h3sw-town-knight.webp" alt="Город Рыцаря" width="49%" /></a>
  <a href="media/h3sw-town-warlock.webp"><img src="media/h3sw-town-warlock.webp" alt="Цитадель Чернокнижника" width="49%" /></a>
</p>

## Локализация

Лаунчер и модпак поддерживают два языка; переключение доступно прямо в шапке лаунчера.

| | Язык | Статус |
| --- | --- | --- |
| 🇷🇺 | Русский | ✅ Поддерживается |
| 🇬🇧 | English | ✅ Поддерживается |

## Лаунчер и онлайн-лобби

Официальный лаунчер для Windows и macOS берёт на себя установку в один клик, автоматическое обновление компонентов, проверку целостности файлов, резервное копирование и проверку совместимости сохранений, каталог карт и встроенное онлайн-лобби со списком друзей.

<p align="center">
  <a href="media/h3sw-launcher.webp"><img src="media/h3sw-launcher.webp" alt="H3SW Launcher" width="760" /></a>
</p>

> [!NOTE]
> Опциональные клиентские улучшения движка можно в любой момент включить или выключить на вкладке **«Компоненты»** в лаунчере — сохранения и совместимость с базовым VCMI 1.7.5 при этом сохраняются.

## Установка

1. Скачайте **H3SW Launcher** для Windows или macOS на сайте [slop-wars.ru](https://slop-wars.ru/) (список изменений доступен в разделе [Releases](https://github.com/KitaevNikolay/H3SW-Public/releases/latest)).
2. Запустите лаунчер и укажите папку с установленной **Heroes of Might and Magic III Complete** (оригинальные папки `Data` и `Mp3` импортируются бережно, без изменения исходной копии игры).
3. Нажмите **«Установить / Играть»** — движок, модпак и все последующие обновления загрузятся автоматически.

## Системные требования

- **Операционная система:** Windows 10 или новее (x64), macOS 12 или новее (Apple Silicon или Intel)
- **Процессор:** любой 64-битный двухъядерный процессор
- **Оперативная память:** 4 ГБ ОЗУ
- **Графика:** 1 ГБ видеопамяти, OpenGL 3.0 или DirectX 10 (работает и на встроенной графике)
- **Оригинальная игра:** собственная копия *Heroes of Might and Magic III Complete* (папки `Data` и `Mp3`)

## Сохранения

Пути хранения сохранений по умолчанию (или `<Папка установки>\profile\Saves`, если в лаунчере выбрана другая папка):

| Платформа | Расположение |
| --- | --- |
| Windows | `%LOCALAPPDATA%\H3SW\profile\Saves` |
| macOS | `~/Library/Application Support/H3SW/profile/Saves` |

## Баг-репорты и предложения

Этот публичный репозиторий используется как витрина и официальный трекер задач **Heroes III: The Slop Wars**:

- Нашли ошибку в игре, лаунчере или онлайн-лобби? [Создать баг-репорт](https://github.com/KitaevNikolay/H3SW-Public/issues/new?template=bug_report.yml)
- Есть идея по балансу, графике или удобству? [Предложить улучшение](https://github.com/KitaevNikolay/H3SW-Public/issues/new?template=feature_request.yml)
- История обновлений ведётся в [CHANGELOG.md](CHANGELOG.md).

## Открытые компоненты

В основе лежит игровой движок [VCMI](https://github.com/vcmi/vcmi), распространяемый под лицензией **GPLv2+**. Исходный код опциональных клиентских патчей и полный текст лицензии `GPL-2.0.txt` поставляются в составе релизных сборок.

---

<sub>Heroes III: The Slop Wars — независимый фанатский проект для VCMI, не аффилированный с Ubisoft, 3DO или New World Computing. Heroes of Might and Magic является торговой маркой соответствующих правообладателей.</sub>
