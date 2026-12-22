# Urban Chaos — русская локализация

> Я **@!!ex**, 20 лет в геймдеве. Сейчас занимаюсь восстановлением старых игр. Перед вами один из таких проектов.
>
> Если интересно помочь, следить за работой или поддержать: [YouTube](https://www.youtube.com/@basovav) · [VK](https://vk.com/gamesdev_ab) · [Boosty](https://boosty.to/gamesdev) · [Все проекты на GitHub](https://github.com/GamesDevProjects)

Полный русский перевод и озвучка Urban Chaos (1999) для [OpenChaos](https://github.com/UltimaBeaR/OpenChaos), открытого порта игры на современные системы.

- Переведены все тексты: меню, брифинги, сообщения миссий, реплики прохожих.
- Озвучено больше 1500 реплик: сюжетные персонажи, диспетчер, банды и второстепенные роли. У каждого персонажа свой голос.
- Своя звуковая дорожка для сюжетного ролика.
- Свои кириллические шрифты в стиле оригинала.

Мод ничего не заменяет в файлах игры. Его можно в любой момент выключить в меню.

## Что нужно

1. **Своя копия Urban Chaos** (GOG, Steam или диск). Мод не содержит игровых данных.
2. **OpenChaos с поддержкой локализаций.** Это наш форк, последний релиз: https://github.com/GamesDevProjects/OpenChaos/releases/latest

## Установка

Мод кладётся в папку `localizations` рядом с `OpenChaos.exe`. Подойдёт и папка пользователя `%APPDATA%\OpenChaos\localizations`.

**Архивом.** Скачайте `UrbanChaos-Russian-<версия>.zip` из [релизов](https://github.com/GamesDevProjects/UrbanChaos-Russian/releases/latest) и распакуйте в `localizations`. Должно получиться `localizations\russian\mod.json`.

**Через git.** Удобно для обновлений:

```
cd <папка игры>\localizations
git clone https://github.com/GamesDevProjects/UrbanChaos-Russian.git russian
```

Обновление — `git pull` в папке `russian`.

Дальше в игре: **Options → Game → Language → RUSSIAN**, затем выберите **Apply & Restart** — игра сама перезапустится уже на русском.

Текст меняется только после рестарта миссии: загрузка из сохранения покажет старый текст.

## Версия 18+

Есть вторая версия перевода, «НеДетсад»: без цензуры, с матом в речи бандитов. Она не выкладывается в свободный доступ. Её можно получить на Бусти: https://boosty.to/gamesdev

## Об авторах

Перевод и озвучка сделаны с нуля, без использования старых пиратских переводов. Голоса созданы в ElevenLabs. Звук оригинала мод не содержит.

Сделано проектом Basov Works. Поддержать работу: https://boosty.to/gamesdev

## Лицензия

- **Перевод (`strings.tsv`) и озвучка (`voice/`):** распространяются по лицензии [CC BY-NC-SA 4.0](LICENSE) (указание авторства, некоммерческое использование, сохранение условий).
- **Шрифты (`font2d.*`, `menufont.*`):** построены на Finlandica Headline и Fira Sans Extra Condensed и распространяются по SIL Open Font License 1.1 (тексты лицензий в `LICENSE-fonts/`).
- **Коммерческое использование:** если вы хотите использовать локализацию в коммерческом проекте (например, в официальном издании или платном релизе), напишите на alexander@basov.link для получения отдельной лицензии.
- **Вклад (Pull Requests):** отправляя pull request в этот репозиторий, вы соглашаетесь, что ваш вклад распространяется под лицензией CC BY-NC-SA 4.0, и предоставляете владельцу репозитория бессрочное неисключительное право использовать, изменять и распространять его, в том числе в коммерческих целях и на условиях отдельных лицензий.

---

*English:* a complete Russian translation and voice-over of Urban Chaos for OpenChaos. You need your own copy of the game and an OpenChaos build with localization support (https://github.com/GamesDevProjects/OpenChaos/releases/latest). Clone or unpack this repository into `localizations/russian`, then choose RUSSIAN under Options → Game → Language and confirm Apply & Restart.

*License:* the translation (`strings.tsv`) and voice-over (`voice/`) are licensed under [CC BY-NC-SA 4.0](LICENSE); fonts are licensed under SIL OFL 1.1 (`LICENSE-fonts/`). For commercial licensing inquiries, contact alexander@basov.link. By submitting a pull request to this repository, you agree that your contribution is licensed under CC BY-NC-SA 4.0 and grant the repository owner a perpetual, non-exclusive license to use, modify, and distribute it, including for commercial purposes and under separate license terms.
