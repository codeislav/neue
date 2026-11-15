# Neue — Privacy Policy

*Effective November 15, 2026*

[Русская версия ниже](#ru)

Neue is a browser extension that changes the interface of the YouTube website (www.youtube.com) in your browser. It does not collect, sell or share your personal data. It has no servers of its own, no analytics, no ads and no tracking.

## Data stored on your device

The extension keeps only what it needs to work, in your browser:

- **Your settings** (videos per row, which buttons to show, glass opacity, which keys the hotkeys use and so on), in the browser's extension storage. If your browser syncs extension data between your devices (Chrome through your Google account, Firefox through your Firefox account, and so on), it syncs them as it does for other extensions; the developer has no access to them. The settings panel asks the browser which character a key makes on your keyboard layout (the browser's Keyboard Map API) only to show the name of a key you assign to a hotkey; that is not stored or sent anywhere.
- **YouTube's interface language and theme** (light or dark), in the browser's extension storage, so the settings panel speaks the same language as YouTube and follows its theme.
- **On www.youtube.com, in the site's local storage:**
  - the link to your own channel, together with the address of your account picture to tell which account it belongs to, for the "My channel" button;
  - which video each channel shows as its welcome video (video IDs, for up to 100 channels), for the "Welcome" button;
  - whether the loading screen is on, and whether YouTube is in its light or dark theme, so the loading screen shows the right colours from its first frame;
  - the margin from the screen edge (a copy of that setting), so pages are laid out with it from their first frame;
  - where and how big the player was on a video's page, for each window size, video shape and margin, so that a video's page opened again shows its player in place from the first frame; and where the player was on the Shorts page, for each window size, for the same reason;
  - the shapes of YouTube's own icons (on video cards, under a video, in comments, in search and on playlist pages), each by its place or its button's label, and how many times each shape was seen there, so they are drawn from the first frame instead of appearing later. A button's label can name a channel or a video (the bell on a channel's page names the channel); like everything here, it stays in your browser;
  - the pop-up player's stream chat window: where it was left in full screen, and what was left open beside the player (recommendations or chat), so they open the same way next time;
  - whether autoplay is on in the pop-up player;
  - the width of the header's buttons on the right, so the header keeps their place until YouTube draws them.
- **On www.youtube.com, in the site's session storage, only until you close the pop-up player or the tab:** the video open in the pop-up player and the second you are at (for a Short, also the video IDs of the block it was opened from), so a reloaded or reopened tab brings it back.
- **In the settings panel's own storage**, the settings page opened last and the theme last seen, so the panel opens in it at once.

## Network requests

The extension connects only to YouTube, the site you are already on:

- When you open a video in the pop-up player, it loads that video's YouTube page, with your YouTube cookies, as opening the page yourself would. For a Short it loads the Short's page. For a mix or a playlist it loads the video's page together with its list, which shows the list beside the player. This shows the video's channel, the Subscribe, like and save buttons with your own state, and the video's chapters. To show a video's end screen and info cards, it asks YouTube's player service for that video's data once more, also with your YouTube cookies. When you open its comments, YouTube's own comments panel loads them from YouTube, as on the video's page. When you open a Short's track, it asks YouTube for more Shorts with that track as you scroll through them, with your YouTube cookies, as YouTube's own page does. When you open a video's side panel in the pop-up player (timeline, chapters or transcript), it asks YouTube for its content with a POST request to www.youtube.com/youtubei/v1/get_panel, using YouTube's own client context and your YouTube cookies, as YouTube's own page does.
- When the pointer rests on a video on the home page or a channel page, or when you open it, it asks YouTube's oEmbed service (youtube.com/oembed) for the video's size, so that the pop-up player opens in the video's shape.
- To find a channel's welcome video, it may load the channel's YouTube page without your cookies.
- When you open a stream's chat in the pop-up player, it loads YouTube's own live chat page, with your YouTube cookies, as the watch page does.
- It shows video thumbnails from YouTube's image server (i.ytimg.com).
- While you scroll the feed or the comments, it lets YouTube's own page load the next videos, comments and their pictures a little ahead of where you are — from YouTube, as the page would anyway once you scroll there.

A screenshot from the player's button is made in your browser: it is saved to your computer and copied to your clipboard, and goes nowhere else.

Nothing is sent to the developer or to anyone else.

## What the extension does not do

- It does not collect personal information, browsing history, what you watch or what you type.
- It does not use analytics, advertising or tracking of any kind.
- It does not sell or transfer data to third parties.
- It does not load or run code from the internet: all its code is in the package reviewed by the store you installed it from (Chrome Web Store, Microsoft Edge Add-ons, Opera add-ons, Firefox Add-ons or the App Store).
- It does not run on any site other than www.youtube.com.

## Settings file

"Export" in the settings saves your settings to a JSON file on your computer, only when you ask for it. "Import" reads such a file from your computer.

## Removing the data

Removing the extension deletes its settings and its extension storage. The entries it kept in www.youtube.com's local and session storage (their names start with `ytg-`) go away when you clear YouTube's site data in your browser's settings. "Reset all" in the extension's settings restores the default settings.

## Changes

If this policy changes, the new version is published at this address with a new date.

## Contact

Questions about privacy: https://github.com/codeislav/neue/issues, or the support section of Neue's page in the store you installed it from.

Neue is an independent project and is not affiliated with or endorsed by YouTube or Google.

---

<a id="ru"></a>

# Neue — Политика конфиденциальности

*Действует с 15 ноября 2026 года*

Neue — расширение для браузера, которое меняет интерфейс сайта YouTube (www.youtube.com) в вашем браузере. Оно не собирает, не продаёт и не передаёт ваши персональные данные. У него нет своих серверов, аналитики, рекламы и слежки.

## Что хранится на вашем устройстве

Расширение хранит в браузере только то, что нужно для работы:

- **Ваши настройки** (видео в ряду, какие кнопки показывать, плотность стекла, какие клавиши назначены горячим клавишам и т. д.) — в хранилище расширений браузера. Если браузер синхронизирует данные расширений между вашими устройствами (Chrome — через аккаунт Google, Firefox — через аккаунт Firefox и т. д.), он переносит и их, как настройки других расширений; у разработчика доступа к ним нет. Панель настроек спрашивает у браузера, какой символ даёт клавиша в вашей раскладке (Keyboard Map API браузера), только чтобы показать название клавиши, которую вы назначаете горячей; это нигде не хранится и никуда не отправляется.
- **Язык интерфейса YouTube и его тема** (светлая или тёмная) — в хранилище расширений браузера, чтобы панель настроек говорила на том же языке, что и YouTube, и была в его теме.
- **На www.youtube.com, в локальном хранилище сайта:**
  - ссылка на ваш канал вместе с адресом картинки аккаунта, чтобы понять, к какому аккаунту она относится, — для кнопки «Мой канал»;
  - какое видео каждый канал показывает в приветствии (идентификаторы видео, не больше 100 каналов) — для кнопки «Приветствие»;
  - включена ли заставка и какая тема у YouTube, светлая или тёмная, — чтобы заставка была нужного цвета с первого кадра;
  - отступ от края экрана (копия этой настройки) — чтобы страницы раскладывались с ним с первого кадра;
  - где и какого размера был плеер на странице видео — для каждого размера окна, формы видео и отступа, — чтобы при повторном открытии страницы видео плеер стоял на месте с первого кадра; и где был плеер на странице Shorts — для каждого размера окна, для того же;
  - формы значков самого YouTube (на карточках видео, под видео, в комментариях, в поиске и на страницах плейлистов), каждая по своему месту или подписи своей кнопки, и сколько раз каждая форма там встретилась — чтобы рисовать их с первого кадра, а не ждать, пока они догрузятся. Подпись кнопки может называть канал или видео (колокольчик на странице канала называет канал); как и всё здесь, она остаётся в вашем браузере;
  - окно чата трансляции во всплывающем плеере: где оно стояло на весь экран и что было открыто рядом с плеером (рекомендации или чат), чтобы в следующий раз всё открылось так же;
  - включено ли автовоспроизведение во всплывающем плеере;
  - ширина кнопок справа в шапке — чтобы шапка держала для них место, пока YouTube их не нарисует.
- **На www.youtube.com, в сессионном хранилище сайта, только пока вы не закрыли всплывающий плеер или вкладку:** какое видео открыто в плеере и на какой оно секунде (для Shorts ещё идентификаторы видео из блока, откуда он открыт), чтобы обновлённая или заново открытая вкладка вернула его.
- **В хранилище самой панели настроек** — какая страница настроек была открыта последней и какая тема была последней, чтобы панель сразу открывалась в ней.

## Сетевые запросы

Расширение обращается только к YouTube — сайту, на котором вы и так находитесь:

- Когда вы открываете видео во всплывающем плеере, оно загружает страницу этого видео на YouTube с вашими куками YouTube — так же, как если бы вы открыли её сами. Для Shorts оно загружает страницу этого Shorts. Для микса или плейлиста оно загружает страницу видео вместе со списком, чтобы показать список рядом с плеером. Так под видео появляются канал, кнопки «Подписаться», лайка и «Сохранить» в вашем состоянии, а на шкале — главы видео. Чтобы показать конечную заставку и подсказки видео, оно ещё раз запрашивает данные этого видео у сервиса плеера YouTube, тоже с вашими куками YouTube. Когда вы открываете комментарии, их загружает с YouTube собственная панель комментариев YouTube — так же, как на странице видео. Когда вы открываете трек Shorts, оно по мере прокрутки запрашивает у YouTube другие Shorts с этим треком, с вашими куками YouTube, — так же, как собственная страница YouTube. Когда вы открываете боковую панель видео во всплывающем плеере («Хронология», «Эпизоды» или «Расшифровка видео»), оно запрашивает её содержимое у YouTube POST-запросом к www.youtube.com/youtubei/v1/get_panel, с собственным клиентским контекстом YouTube и вашими куками YouTube, — так же, как собственная страница YouTube.
- Когда курсор задерживается на видео на главной или на странице канала или вы его открываете, оно спрашивает у сервиса oEmbed YouTube (youtube.com/oembed) размер видео, чтобы всплывающий плеер открылся в форме ролика.
- Чтобы найти приветственное видео канала, оно может загрузить страницу канала на YouTube без ваших кук.
- Когда вы открываете чат трансляции во всплывающем плеере, оно загружает страницу чата самого YouTube с вашими куками YouTube — так же, как страница видео.
- Превью видео показываются с сервера картинок YouTube (i.ytimg.com).
- Когда вы листаете ленту или комментарии, оно позволяет странице YouTube загрузить следующие видео, комментарии и их картинки чуть заранее — с YouTube, как страница и так сделала бы, когда вы до них долистаете.

Скриншот по кнопке в плеере делается в вашем браузере: он сохраняется на компьютер и копируется в буфер обмена, больше никуда не уходит.

Разработчику и кому-либо ещё ничего не отправляется.

## Чего расширение не делает

- Не собирает персональные данные, историю браузера, то, что вы смотрите или вводите.
- Не использует аналитику, рекламу и любую слежку.
- Не продаёт и не передаёт данные третьим лицам.
- Не загружает и не запускает код из интернета: весь его код — в пакете, который проверил магазин, откуда вы его установили (Chrome Web Store, Microsoft Edge Add-ons, Opera add-ons, Firefox Add-ons или App Store).
- Не работает ни на каких сайтах, кроме www.youtube.com.

## Файл настроек

«Экспорт» в настройках сохраняет ваши настройки в файл JSON на вашем компьютере — только когда вы сами об этом просите. «Импорт» читает такой файл с вашего компьютера.

## Как удалить данные

При удалении расширения удаляются его настройки и хранилище. Записи в локальном и сессионном хранилищах www.youtube.com (их названия начинаются с `ytg-`) удаляются вместе с данными сайта YouTube в настройках браузера. «Сбросить всё» в настройках расширения возвращает настройки по умолчанию.

## Изменения

Если политика изменится, новая версия будет опубликована по этому же адресу с новой датой.

## Связь

Вопросы о конфиденциальности — https://github.com/codeislav/neue/issues или раздел поддержки на странице Neue в магазине, откуда вы его установили.

Neue — независимый проект, не связанный с YouTube и Google и не одобренный ими.
