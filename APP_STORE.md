# Публикация HayKeys в App Store

Тексты сверены с кодом HayKeys 1.4.34 (50).

## Сделать до отправки

- [ ] Заменить `[DEVELOPER NAME]` и `[SUPPORT EMAIL]` в `privacy.html` и `support.html`. Apple не принимает заглушки (п. 2.1) и требует рабочий контакт (п. 1.5). Проверка, ничего не должно найтись: `grep -nE "\[(DEVELOPER|SUPPORT)" *.html`
- [ ] Влить ветку в `main` и открыть три страницы без входа в GitHub
- [ ] Собрать архив на Mac: `bash scripts/archive_appstore.sh TEAM_ID https://alikz0.github.io/haykeys-website/privacy.html`
- [ ] Проверить архив в Organizer (Validate) и сборку в TestFlight на iPhone
- [ ] Сделать скриншоты на iPhone
- [ ] Заполнить App Store Connect текстами ниже

## Что проверить в приложении

- **Удержание клавиши ввода скрывает клавиатуру.** П. 4.4.1 запрещает назначать клавишам посторонние действия и приводит в пример удержание return. Есть риск отказа; безопаснее убрать жест или перенести его на отдельную кнопку.
- **Языки в App Store.** Переводы лежат в коде, а в `Info.plist` указан только `ru`, поэтому App Store может показать один русский язык. Добавьте в `App/Info.plist` ключ `CFBundleLocalizations`: `ru`, `en`, `hy`, `de`.

## App Store Connect

| Поле | Значение |
|---|---|
| Privacy Policy URL | `https://alikz0.github.io/haykeys-website/privacy.html` |
| Support URL | `https://alikz0.github.io/haykeys-website/support.html` |
| Marketing URL | `https://alikz0.github.io/haykeys-website/` |
| Category | Utilities |
| App Privacy | Data Not Collected |
| Name | HayKeys: Armenian Keyboard |
| Subtitle | Offline typing and suggestions |
| Keywords | `armenia,hayeren,հայերեն,ստեղնաշար,autocorrect,spelling,dictionary,input,language` |

### Description (English)

```
HayKeys is an Armenian keyboard for iPhone. It works offline and does not need an account.

• Word suggestions based on the words you have just typed
• Spelling suggestions and autocorrection, each with its own switch
• Optional personal learning, stored on your iPhone and off by default
• Three letter sizes, light and dark appearance
• A clipboard history in the app that holds only the texts you add

Typing, suggestions and corrections work without Full Access. Full Access is needed only for the optional clipboard preview.

HayKeys does not send what you type or copy to a server. There are no ads, analytics or tracking.
```

### Описание (русский)

```
HayKeys — армянская клавиатура для iPhone. Работает без интернета и регистрации.

• Подсказки с учётом предыдущих слов
• Правописание и автокоррекция с отдельными переключателями
• Личное обучение по желанию: данные хранятся на iPhone, по умолчанию выключено
• Три размера букв, светлая и тёмная тема
• История буфера в приложении: только тексты, которые вы добавили сами

Ввод, подсказки и исправления работают без полного доступа. Он нужен только для необязательного предпросмотра буфера.

HayKeys не отправляет набранный и скопированный текст на сервер. Рекламы, аналитики и отслеживания нет.
```

### Notes for Review

```
HayKeys is an Armenian keyboard extension with a containing app. No account is needed.

To test:
1. Settings > General > Keyboard > Keyboards > Add New Keyboard > HayKeys.
2. Open the HayKeys app, tap the practice text field, hold the globe key and choose HayKeys.
3. Type "բար". Word suggestions appear above the keys.
4. Tap the gear key next to 123 to open the keyboard settings.

Full Access is optional. It is used only for the clipboard preview, which is off by default. To test it, allow Full Access, turn on Clipboard preview in the keyboard settings, copy text and open the keyboard.

Personal learning is off by default. When it is on, words and their frequencies are stored on the device. "Clear personal dictionary" in the keyboard settings erases them.

The app and the keyboard make no network requests. Dictionaries are bundled; their sources and licenses are listed in the app.
```
