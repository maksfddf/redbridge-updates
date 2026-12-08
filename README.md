# RedBridge - обновления

**Автор:** Vanin Makar (maksfddf)

Публичный канал подписанных обновлений RedBridge. Здесь публикуются только готовые сборки и подписанный файл `latest.json`. Исходный код в этом репозитории не хранится, он лежит в закрытом репозитории.

## Как проверяется обновление

Приложение не доверяет файлу из интернета, пока не проверит его:

1. подпись Ed25519 файла `latest.json` публичным ключом, зашитым в приложение;
2. отпечаток ключа автора `authorKey`;
3. SHA-256 скачанной сборки, сверяется с подписанным манифестом.

Без приватного ключа автора подделать обновление нельзя, а подмена файла в релизе не пройдёт проверку хэша.

## Что здесь лежит

| Файл | Назначение |
| --- | --- |
| `latest.json` | манифест обновления: версия, файлы, размеры, хэши |
| `latest.json.sig` | подпись манифеста |
| `app.asar`, `win-app.asar` | код приложения для macOS и Windows |
| `RedBridge-<версия>.apk` | сборка для Android |

## Условия использования

Материалы являются собственностью автора. Копирование, изменение, распространение и использование без письменного разрешения запрещены. Сторонние компоненты сохраняют свои лицензии и атрибуцию. Подробности в файлах `LICENSE` и `COPYRIGHT-NOTICE.md`.

## Ссылки

- Сайт для учителей: https://maksfddf.github.io/redbridge-app/
- APK, asar и манифест: раздел Releases этого репозитория

---

© 2026 Vanin Makar (maksfddf). Все права защищены.

## English

**Author:** Vanin Makar (maksfddf)

Public feed of signed RedBridge updates. Only ready builds and the signed `latest.json` manifest are published here. The source code is not stored in this repository; it lives in a private repository.

Every update is verified by the app before use: the Ed25519 signature of `latest.json` is checked against a public key baked into the app, the author key fingerprint is compared, and the SHA-256 of the downloaded build must match the signed manifest. Without the author's private key an update cannot be forged, and replacing a release asset fails the hash check.

## Terms of use

All original materials are proprietary. Copying, modification, distribution or use without prior written permission is prohibited. Third-party components keep their own licenses and attribution. See `LICENSE` and `COPYRIGHT-NOTICE.md`.

© 2026 Vanin Makar (maksfddf). All rights reserved.
