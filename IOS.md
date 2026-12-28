# VISPL на iPhone и iPad

В App Store VISPL нет. Ставим его сами через **SideStore**: это «магазин» на телефоне, который подписывает приложения вашим Apple ID.

> Проверено на iPad с iPadOS 15.8.8. Нужна iOS 15 или новее.

> [!IMPORTANT]
> ### Что-то пошло не так? Сначала перезапустите
> Почти любая непонятная ошибка SideStore лечится так:
> 1. Смахните **SideStore** и **WireGuard** из списка запущенных приложений.
> 2. Откройте **WireGuard** и включите туннель **SideStore**.
> 3. Откройте **SideStore** и проверьте **Settings → Health Check**.
> 4. Повторите то, что не получилось.
>
> Не помогло — загляните в [частые проблемы](#частые-проблемы).

## Что понадобится

- **Компьютер с Windows и кабель.** Нужны один раз, на первую установку.
- **Apple ID.** Подойдёт обычный бесплатный, можно завести отдельный.
- **Минут 20–30.**

Бесплатный Apple ID подписывает приложения **на 7 дней**, потом подпись надо продлевать. Компьютер для этого не нужен: продление делается кнопкой в SideStore (шаг 7).

## Коротко

1. Через программу iloader на компьютере ставим на телефон SideStore.
2. Кладём в SideStore файл связи с телефоном (pairing-файл).
3. Настраиваем Anisette, чтобы вход в Apple ID не вылетал.
4. Ставим WireGuard и включаем туннель от SideStore.
5. Входим в SideStore под Apple ID.
6. Ставим VISPL.
7. Раз в 7 дней продлеваем подпись.

Ниже каждый шаг подробно. Красными рамками на скринах отмечено, куда нажимать; цифры показывают порядок.

---

## 1. Ставим SideStore через iloader

1. На компьютере установите **iTunes** с [сайта Apple](https://www.apple.com/itunes/). Сам iTunes не понадобится, нужны только драйверы для iPhone.
   <!-- [ТЕСТ] Проверить: обязателен ли iTunes именно с сайта Apple (не из Microsoft Store) для iloader. -->
2. Скачайте iloader со страницы [Releases на GitHub](https://github.com/nab138/iloader/releases/latest). Для Windows это файл `.exe` или `.msi`.
   > Скачивайте именно с GitHub: кнопка на сайте iloader ведёт на страницу с подпиской.
3. Скачайте наш SideStore: [`SideStore.ipa`](https://github.com/arcwagner1337/vispl_releases/releases/download/customSidestore/SideStore-0.7.0-fork+62964ae.mm0452ddd.ipa).
   <details>
   <summary>Почему не обычный SideStore?</summary>
   <br>

   В обычном SideStore на iOS 15 продление и установка падают с ошибкой `peer closed connection without sending TLS close_notify`. В нашей сборке это исправлено, и исправление отправлено авторам SideStore. Когда его примут, можно будет ставить и официальную версию.
   </details>
4. Подключите телефон кабелем, разблокируйте его и нажмите «Доверять этому компьютеру».
5. Откройте iloader. В блоке **New Login** введите Apple ID и пароль и нажмите **Login** (1). Телефон должен появиться в списке **iDevice**. Нажмите **Import IPA** (2).

   <img src="assets/ios/01-iloader-login.jpg" width="100%">

6. Выберите скачанный `SideStore.ipa`. Подождите, пока появится **Operation completed**.

   <img src="assets/ios/02-iloader-ipa.jpg" width="49%"> <img src="assets/ios/03-iloader-done.jpg" width="49%">

7. На телефоне откройте **Настройки → Основные → VPN и управление устройством**. Выберите свой Apple ID и нажмите **Доверять**.

   <img src="assets/ios/05-trust-general.jpg" width="32%"> <img src="assets/ios/06-trust-profile.jpg" width="32%"> <img src="assets/ios/07-trust-confirm.jpg" width="32%">

> На iOS 16 и новее нужен ещё и **режим разработчика**: **Настройки → Конфиденциальность и безопасность → Режим разработчика**, включите и перезагрузите телефон.

## 2. Pairing-файл

Этот файл позволяет SideStore подписывать приложения прямо на телефоне, без компьютера.

1. Телефон всё ещё подключён кабелем. В iloader откройте **Manage Pairing File** (1) и нажмите **Place** напротив SideStore (2).

   <img src="assets/ios/04-iloader-place.jpg" width="100%">

2. Откройте SideStore на телефоне. Пройдите приветствие: на экранах **Pairing File**, **LocalDevVPN** и **Apple ID** нажимайте **Set Up Later**, в конце нажмите **Open SideStore**.

   <img src="assets/ios/08-onboarding.jpg" width="49%"> <img src="assets/ios/09-open-sidestore.jpg" width="49%">

3. SideStore попросит pairing-файл. Нажмите **Select File** и выберите **На iPad (На iPhone) → SideStore → `PairingFile_Lockdown.plist`**.

   <img src="assets/ios/10-select-file.jpg" width="49%"> <img src="assets/ios/11-pick-lockdown.jpg" width="49%">

> Нужен именно `PairingFile_Lockdown.plist`, файл `PairingFile_RemoteRP.plist` не подойдёт. Выбирать надо вручную, даже если iloader уже положил файл.

Компьютер больше не нужен, кабель можно отключить.

## 3. Настраиваем Anisette

Без этого SideStore может вылетать при входе в Apple ID.

Все настройки ниже — во вкладке **Settings**. Часть из них лежит прямо на главной странице настроек, часть — в разделе **User Customizations**.

<img src="assets/ios/12-settings.jpg" width="49%">

1. **User Customizations**: выключите **On-Device Anisette** (1) и нажмите **Restart Now**. SideStore перезапустится.

   <img src="assets/ios/13-anisette.jpg" width="49%"> <img src="assets/ios/14-restart.jpg" width="49%">

2. **Settings → Anisette Servers** (пролистайте главную страницу настроек вниз): выберите **jkcoxson** (`mac-ani.jkcoxson.com`). Внизу списка выключите **Enable Auto Rotation**.

   <img src="assets/ios/15-anisette-servers.jpg" width="32%"> <img src="assets/ios/16-jkcoxson.jpg" width="32%"> <img src="assets/ios/17-autorotation.jpg" width="32%">

3. **User Customizations → Anisette Client Configuration** (пункт 2 на скрине выше). В блоке **Remote Server Sync** нажмите **Fetch** (1), затем **Save as Overrides** (2).

   <img src="assets/ios/18-client-config.jpg" width="49%">

4. **User Customizations → Reset adi.pb** (пункт 3). Оставьте галочку **Keep header customizations** (1) и нажмите **Reset & Sign Out** (2).

   <img src="assets/ios/19-reset-adi.jpg" width="49%">

## 4. WireGuard

Через этот туннель SideStore «разговаривает» с самим телефоном. Никуда наружу туннель не ходит.

1. **Settings → User Customizations**, раздел **EMProxy & WireGuard**: включите **EMProxy (WireGuard) Server** (1) и нажмите **Restart Now**.

   <img src="assets/ios/20-emproxy.jpg" width="49%"> <img src="assets/ios/21-restart.jpg" width="49%">

2. Там же нажмите **Export WireGuard Config** (2) → **Save to Files** → **На iPad (На iPhone)** → **Сохранить**.

   <img src="assets/ios/22-save-to-files.jpg" width="49%"> <img src="assets/ios/23-save-ipad.jpg" width="49%">

3. Поставьте из App Store приложение [**WireGuard**](https://apps.apple.com/app/wireguard/id1441195209) от WireGuard Development Team.

   <img src="assets/ios/24-wireguard-app.jpg" width="49%">

4. В WireGuard нажмите **+ → Создать из файла или архива** и выберите файл **SideStore**, который сохранили в пункте 2. Разрешите добавить конфигурацию VPN.

   <img src="assets/ios/25-wg-from-file.jpg" width="32%"> <img src="assets/ios/26-wg-pick-conf.jpg" width="32%"> <img src="assets/ios/27-wg-allow.jpg" width="32%">

5. Включите туннель **SideStore**.

   <img src="assets/ios/28-wg-on.jpg" width="49%">

> Если стоит **LocalDevVPN**, выключите его. На iOS 15 он не работает и мешает WireGuard.

## 5. Вход в Apple ID

1. **Settings → Sign in with Apple ID**. Войдите под тем же Apple ID, что и в iloader.
2. Код подтверждения придёт на ваши устройства Apple, обычно на этот же телефон.

   <img src="assets/ios/29-signin.jpg" width="49%"> <img src="assets/ios/30-signin-form.jpg" width="49%">

Проверьте: **Settings → Health Check** должен показывать **SideStore Ready**. Пункт про DDI можно не трогать, для установки он не нужен.

> Заглядывайте в Health Check каждый раз перед установкой или продлением. Если там что-то не зелёное, установка всё равно упадёт.

<img src="assets/ios/31-health.jpg" width="49%">

<details>
<summary>Код не приходит или SideStore всё равно вылетает</summary>
<br>

Сначала проверьте пароль: при неверном пароле код просто не приходит, а ошибки SideStore не показывает.

Если вылетает, ещё раз пройдите шаг 3, особенно **Fetch → Save as Overrides** и **Reset adi.pb**.
</details>

**Сразу после входа** откройте **My Apps** и нажмите **Refresh All**. SideStore переподпишет сам себя вашим Apple ID. Дождитесь, пока закончит, и только потом ставьте приложения и трогайте остальное.

<img src="assets/ios/35b-refresh-first.jpg" width="49%">

## 6. Установка VISPL

1. На телефоне скачайте [`vispl.ipa`](https://github.com/arcwagner1337/vispl_releases/releases/latest/download/vispl.ipa) (в Safari или любом другом браузере).
2. WireGuard включён? В SideStore откройте **My Apps**, нажмите **+** (1) → **Choose from Files** (2).

   <img src="assets/ios/32-install-plus.jpg" width="49%">

3. Выберите `vispl.ipa` в папке «Загрузки» и нажмите **Install**. Подождите, пока SideStore подпишет и установит приложение.

   <img src="assets/ios/33-pick-ipa.jpg" width="49%"> <img src="assets/ios/34-install.jpg" width="49%">

<!-- [ТЕСТ] «+ → Install from URL» с прямой ссылкой на vispl.ipa падает с ошибкой про bundle ID (04.12) — разобраться, пока не советовать. -->

## 7. Продление раз в 7 дней

1. Включите туннель в WireGuard.
2. В SideStore на вкладке **My Apps** нажмите **Refresh All**. Рядом с каждым приложением видно, сколько дней подписи осталось.

   <img src="assets/ios/35-refresh.jpg" width="49%">

Если не продлить вовремя, приложения перестанут открываться, но данные не пропадут. Включите WireGuard и нажмите Refresh All, всё заработает снова.

## Обновление VISPL

VISPL сам проверяет новые версии. Когда выйдет новая, на главной появится плашка **«Доступна версия …»**.
1. Включите туннель в WireGuard.
2. Нажмите **Открыть SideStore**. SideStore спросит, ставить ли VISPL: нажмите **Install**.

Плейлисты и настройки сохранятся.
<!-- [ТЕСТ ios-обновлялка] Скрины плашки и диалога SideStore — после первого релиза с обновлялкой. -->

<details>
<summary>Если плашка не появилась или SideStore не открылся</summary>
<br>

Скачайте новый `vispl.ipa` и поставьте его поверх старого, как в [шаге 6 «Установка VISPL»](#6-установка-vispl).
</details>

---

## Частые проблемы

> [!TIP]
> Прежде чем искать свою ошибку ниже, попробуйте [перезапуск SideStore и WireGuard](#что-то-пошло-не-так-сначала-перезапуск): чаще всего помогает он.

<details>
<summary>SideStore ругается на pairing-файл при установке или продлении</summary>
<br>

1. Сначала выберите тот же файл заново. Откройте **Settings → Pairing File Management** (на главной странице настроек, пролистайте вниз).
2. **Зажмите** пункт **Lockdown Pairing File** (1). В появившемся меню нажмите **Import / Replace File** (2) и выберите `PairingFile_Lockdown.plist` из папки SideStore.

   <img src="assets/ios/36-pairing-mgmt.jpg" width="49%"> <img src="assets/ios/37-pairing-replace.jpg" width="49%">

3. Не помогло — повторите шаг 2 целиком, с компьютером и **Place** в iloader.

> Не удаляйте pairing-файл (**Delete Pairing File**) без необходимости. Удалить его легко, а вот поставить обратно можно только через компьютер.
</details>

<details>
<summary>Ошибка «peer closed connection without sending TLS close_notify»</summary>
<br>

Скорее всего, стоит обычный SideStore, а не наш. Поставьте наш (шаг 1) поверх.
</details>

<details>
<summary>«SideStore is unable to reach the device endpoint» / «DeviceEndpointNotInitialized»</summary>
<br>

Туннелю WireGuard мешает другой VPN.
1. Выключите все сторонние VPN и закройте их приложения: смахните их из списка запущенных.
2. В WireGuard удалите туннель **SideStore**.
3. В SideStore снова нажмите **Export WireGuard Config** и заново создайте туннель, как в шаге 4.
4. Проверьте **Settings → Health Check**.
</details>

<details>
<summary>Установка или продление висит и падает по таймауту</summary>
<br>

Проверьте, что туннель WireGuard включён, а LocalDevVPN и другие VPN выключены. Если не помогло, закройте и откройте SideStore.
</details>

<details>
<summary>«Unable to access the shared App Group container»</summary>
<br>

SideStore переподписал другой инструмент, чаще всего Sideloadly (в том числе его автообновление), и подпись осталась без App Group. Перезапуск и **Retry** не помогут.

1. Переустановите SideStore через iloader (шаг 1).
2. Если пользуетесь Sideloadly, не ставьте через него SideStore и уберите SideStore из автообновления Sideloadly. VISPL через Sideloadly ставить можно.
</details>

<details>
<summary>Сколько приложений можно поставить так?</summary>
<br>

С бесплатным Apple ID одновременно работают не больше 3 приложений. SideStore тоже считается, так что место для VISPL есть.
</details>

<br>

[← назад к VISPL](README.md)
