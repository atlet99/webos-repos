# webOS Homebrew Repository

Единый каталог для [Homebrew Channel](https://github.com/webosbrew/webos-homebrew-channel): свои IPK и приложения из внешних репозиториев.

**Адрес каталога:**

```text
https://atlet99.github.io/webos-repos/apps.json
```

**Страница:** <https://atlet99.github.io/webos-repos/>

## Содержание

- [Подключение на телевизоре](#подключение-на-телевизоре)
- [Как это устроено](#как-это-устроено)
- [Добавить свой IPK](#добавить-свой-ipk)
- [Обновить свой IPK](#обновить-свой-ipk)
- [Подписанные IPK](#подписанные-ipk)
- [Сторонний IPK по ссылке](#сторонний-ipk-по-ссылке)
- [Внешний репозиторий](#внешний-репозиторий)
- [Команды](#команды)
- [Публикация и ошибки](#публикация-и-ошибки)

## Подключение на телевизоре

В Homebrew Channel откройте **Settings → Add repository** и вставьте адрес каталога (см. выше).

## Как это устроено

| Источник | Где настраивается | Где лежит IPK |
| --- | --- | --- |
| Свой IPK | `packages/` | В этом репозитории, публикуется на Pages |
| Сторонний IPK по ссылке | `remote-packages.json` | Скачивается в `packages/` автоматически |
| Внешний каталог или манифест | `repositories.json` | На сервере источника |

```mermaid
flowchart LR
    P[packages/] --> B[make build]
    R[remote-packages.json] -->|make sync| P
    E[repositories.json] --> B
    B --> S[_site/apps.json] --> G[GitHub Pages]
```

Каталог собирается после push в `main`, раз в сутки по расписанию и по событию от внешнего проекта.

## Добавить свой IPK

> [!NOTE]
> Нужны `make`, Python 3.11+ с `venv` и `pip`, доступ в интернет; для подписанных IPK — `openssl`, для тестов — `ar`. При первом запуске `make` сам создаст `.venv/` и поставит зависимости.

**1. Положите IPK в `packages/`** с исходным именем, например `com.example.app_1.0.0_all.ipk`. Вложенные папки не сканируются. ID, версию, название и значок сборщик прочитает из `appinfo.json` внутри IPK.

**2. Добавьте описание** `packages/com.example.app.md` — имя без версии и архитектуры:

```markdown
Приложение для просмотра контента на телевизоре.

## Возможности

- Управление пультом.
- Сохранение настроек.

[Страница проекта](https://example.com/myapp)
```

Используйте полные ссылки `https://...`. Поддерживаются заголовки, списки, выделение, ссылки и таблицы. Из Markdown получается полное HTML-описание и короткий текст для списка.

**3. При необходимости добавьте настройки** `packages/com.example.app.json`:

```json
{
  "rootRequired": false,
  "sourceUrl": "https://example.com/myapp",
  "shortDescription": "Короткий текст для списка приложений."
}
```

| Поле | По умолчанию |
| --- | --- |
| `rootRequired` | `false` — по IPK это определить нельзя |
| `sourceUrl` | ссылка на этот GitHub-репозиторий |
| `shortDescription` | начало текста из `.md` |

В итоге:

```text
packages/
  com.example.app_1.0.0_all.ipk   # приложение
  com.example.app.md              # описание для всех версий
  com.example.app.json            # необязательно: настройки
```

**4. Проверьте и опубликуйте:**

```bash
make build
```

Затем закоммитьте IPK, `.md` и `.json` и отправьте в `main`. Папку `_site/` коммитить не нужно.

<details>
<summary>Подробные правила имён и формата IPK</summary>

- Расширение — строго `.ipk` строчными буквами.
- IPK — архив `ar` с одним `data.tar`, `data.tar.gz`, `data.tar.xz` или `data.tar.bz2` и ровно одним `usr/palm/applications/<id>/appinfo.json`. В нём обязательны `id`, `version` и `title`; указанный значок должен быть в пакете.
- Для имени `название_версия_архитектура.ipk` ищется `название.md`. Файл с полным именем IPK без расширения тоже подходит и имеет приоритет. Для `myapp.ipk` — `myapp.md`.
- Те же правила действуют для `.json`. Старые настройки по ID в `packages.json` работают, `.json` рядом с IPK важнее.
- `.md` необязателен, если описание есть в IPK или в `shortDescription`. Иначе сборка подскажет имя нужного файла.
- Вместо `.md` можно положить `descriptions/<id>.html`; `.md` рядом с IPK важнее.
- В описание автоматически добавляется ссылка на этот репозиторий.
- Названия разных приложений могут совпадать, ID — нет.

</details>

## Обновить свой IPK

1. Положите новый IPK рядом со старым. Для подписанного приложения — вместе с новыми `.sig` и `.cert.pem`.
2. Выполните `make build`: сборщик выберет наибольшую версию и удалит старый IPK с его подписью.
3. Закоммитьте новые файлы **и удаление старых**, отправьте в `main`.

> [!IMPORTANT]
> Удаление старых версий делает только локальная сборка. В GitHub Actions файлы в Git не удаляются, поэтому `make build` нужен до push.

Версии сравниваются по PEP 440 (`1.10` новее `1.9`). Имена файлов должны различаться только версией, например `app_1.9_all.ipk` и `app_1.10_all.ipk`. Если версии нельзя сравнить или они равны, сборка остановится и ничего не удалит — уберите лишний IPK вручную.

## Подписанные IPK

Подпись необязательна. Для подписанного IPK положите рядом оба файла из сборки приложения:

```text
packages/com.example.app_1.0.0_all.ipk
packages/com.example.app_1.0.0_all.ipk.sig
packages/com.example.app_1.0.0_all.ipk.cert.pem
```

При первом добавлении `make build` проверит подпись и запишет отпечаток ключа в `trusted-keys.json` — закоммитьте его вместе с IPK. Дальше для этого ID подпись обязательна, а смена ключа остановит сборку.

| Файлы рядом с IPK | Результат |
| --- | --- |
| Нет `.sig` и `.cert.pem`, ключ не закреплён | Неподписанный IPK |
| Есть `.sig` и `.cert.pem` | Подпись проверяется, новый ключ закрепляется |
| Только `.sig` или только `.cert.pem` | Ошибка |
| Ключ закреплён, а подписи нет | Ошибка: нельзя тихо перейти на неподписанную версию |
| `.pem` вместо `.cert.pem` | Не считается сертификатом |

> [!WARNING]
> Первое закрепление ключа основано на доверии к сертификату. Сверьте отпечаток с издателем по независимому каналу. Закрытый ключ в репозиторий не добавляйте.

<details>
<summary>Как проверить подпись вручную</summary>

Сборка проверяет подпись RSA PKCS#1 v1.5 с SHA-256 и срок действия сертификата, а затем публикует IPK, подпись, сертификат и открытый ключ. Ссылки и отпечаток лежат в поле `detachedSignature` манифеста.

```bash
openssl dgst -sha256 -verify com.example.app.pem \
  -signature com.example.app_1.0.0_all.ipk.sig com.example.app_1.0.0_all.ipk
```

Отпечаток открытого ключа:

```bash
openssl pkey -pubin -in com.example.app.pem -outform DER | openssl dgst -sha256
```

Homebrew Channel проверяет только SHA-256 IPK, но не эту подпись. Ключ, скачанный вместе с пакетом, сам по себе издателя не подтверждает.

</details>

## Сторонний IPK по ссылке

Если автор выкладывает IPK по постоянной ссылке, добавьте его в `remote-packages.json`:

```json
{
  "app.gusmovie.tv": {
    "url": "https://gusmovie.net/v1/app/tv/GusMovie.ipk",
    "filename": "GusMovie.ipk"
  }
}
```

`make sync` скачает свежую версию в `packages/`. В Actions это происходит при каждой сборке, бот сам коммитит обновлённый IPK. Описание и настройки добавьте как для своего IPK.

## Внешний репозиторий

Добавьте HTTPS-адрес в массив `repositories.json`, выполните `make build` и отправьте изменения в `main`:

```json
[
  "https://example.com/apps.json",
  "https://github.com/<owner>/<repo>/releases/latest/download/<id>.manifest.json"
]
```

Подходят два вида адресов:

- **Каталог Homebrew Channel** с массивом `packages`. Страницы каталога загружаются все.
- **Манифест одного приложения.** Если проект публикует манифест в GitHub Releases под постоянным именем, ссылка `releases/latest/download/...` всегда указывает на последний релиз.

Внешние IPK не копируются — телевизор скачивает их у источника. Манифесты должны содержать `ipkHash.sha256`. Относительные ссылки становятся абсолютными. Совпадение ID с другим источником или своим IPK останавливает сборку.

> [!CAUTION]
> Внешние подписи не проверяются, а внешние IPK не скачиваются для сверки хеша. При установке Homebrew Channel сверяет только SHA-256 из каталога.

Нет описания у внешнего приложения — создайте `descriptions/<id>.html`. Этот файл заменит описание источника.

<details>
<summary>Мгновенное обновление после релиза внешнего проекта</summary>

Внешний проект может сразу после публикации отправить событие `repository_dispatch` с типом `external-catalog-updated`. Оно запускает наш workflow, и тот заново загружает **все** внешние каталоги. Без события каталог обновится по ежедневному расписанию.

Авторизация через приватный GitHub App:

1. Создайте GitHub App в **Settings → Developer settings → GitHub Apps**; webhook можно отключить.
2. Выдайте право **Contents: Read and write** и установите приложение только на `webos-repos`.
3. В репозитории-источнике сохраните Client ID в переменную Actions `CATALOG_APP_CLIENT_ID`, а private key — в секрет `CATALOG_APP_PRIVATE_KEY`.
4. Добавьте в workflow источника после публикации его каталога:

```yaml
- name: Создать токен GitHub App
  id: catalog-token
  uses: actions/create-github-app-token@64ab729a6294000f5aa4a4bc0b73d1f32bc45510 # v3.3.0
  with:
    client-id: ${{ vars.CATALOG_APP_CLIENT_ID }}
    private-key: ${{ secrets.CATALOG_APP_PRIVATE_KEY }}
    owner: atlet99
    repositories: webos-repos
    permission-contents: write
- name: Обновить объединённый каталог
  env:
    GH_TOKEN: ${{ steps.catalog-token.outputs.token }}
  run: |
    gh api --method POST repos/atlet99/webos-repos/dispatches \
      -f event_type=external-catalog-updated
```

Токен живёт только на время job, постоянный PAT не нужен. Событие не передаёт данных: сборщик всё равно читает `repositories.json`. Отправляйте его после фактической публикации каталога источника.

</details>

## Команды

| Команда | Действие |
| --- | --- |
| `make` / `make help` | Справка по целям |
| `make build` | Собрать страницу и каталог в `_site/` |
| `make sync` | Скачать свежие IPK из `remote-packages.json` |
| `make test` | Тесты генератора |
| `make check` | Тесты, `checkmake` и Ruff |
| `make python-lint` | Ruff |
| `make workflow-lint` | Проверка GitHub Actions через zizmor (без сети: `ZIZMOR_FLAGS=--offline`) |
| `make lint` | `checkmake` для Makefile (ставится отдельно) |
| `make freeze` | Зафиксировать версии прямых зависимостей |
| `make clean` | Удалить `_site/` |

Другой интерпретатор: `make build PYTHON=python3`. Настройки `checkmake` — в `checkmake.ini`.

<details>
<summary>Обновление зависимостей</summary>

В `requirements.txt` перечислены только прямые зависимости.

```bash
source .venv/bin/activate
python -m pip install --upgrade Markdown ruff zizmor packaging
make freeze
make check
```

Новую прямую зависимость сначала установите в `.venv`, затем выполните `make freeze PACKAGES="имя-пакета"`.

</details>

## Публикация и ошибки

Workflow **Deploy GitHub Pages** запускается при push в `main`, ежедневно в 04:00 UTC (запуск по расписанию может задерживаться), по событию `external-catalog-updated` и вручную. Он проверяет workflow (`actionlint`, `zizmor`), Python-код и тесты, затем собирает и публикует каталог. Pull request проверяется, но не публикуется. Один раз включите **Settings → Pages → Source: GitHub Actions**.

> [!TIP]
> Если сборка упала, последняя опубликованная версия каталога остаётся доступной.

| Ошибка | Что делать |
| --- | --- |
| `missing description` | Создайте указанный `.md` (свой IPK) или `descriptions/<id>.html` (внешний) |
| `multiple IPKs` | У одного ID несколько IPK одной версии — удалите лишний |
| `duplicate package ID` | ID есть в нескольких источниках — уберите повтор |
| `cannot compare versions` | Удалите лишний IPK вручную |
| `signed package requires` | Положите и `.sig`, и `.cert.pem` |
| `certificate does not match trusted key` | Ключ сменился — подтвердите у издателя, затем обновите `trusted-keys.json` |
| `invalid certificate, key or RSA-SHA256 signature` | Сертификат просрочен или подпись не от этого IPK |
| `unregistered signing key` (Actions) | Выполните `make build` локально и закоммитьте `trusted-keys.json` |
| `cannot determine GitHub repository URL` | Проверьте remote `origin` (в Actions — `GITHUB_REPOSITORY`) |
| Ошибка загрузки внешнего каталога | Проверьте HTTPS-адрес и доступность источника |

В `_site/` создаются `apps.json`, манифесты своих приложений, страница и `SHA256SUMS` (только для своих IPK). Если адрес сайта меняется, задайте `BASE_URL` (без `/apps.json`) локально и в workflow.
