# cdp-recipes — raw-CDP к WebView приложения

Приложение — WebView-обёртка над web-client. Чтобы читать/драйвить страницу (DOM, JS, сессию, консоль,
JS-бридж) — подключаешь **сырой Chrome DevTools Protocol** к таргету-странице WebView.

**Почему сырой CDP, не Playwright:** `playwright.connectOverCDP` падает на новом WebView приложения
(Chrome ≥150: `Browser context management is not supported`). Ходи прямо к странице по websocket через
`Runtime.evaluate` / `Page.*`. На старом WebView (эмулятор API 26/27, Chromium 58/61) CDP цепляется, но
SPA не стартует — путь прямого `am start` см. в `native-checks-matrix.md`.

Метки `⟪ADAPT⟫` ниже — единственные проектные значения, замени под своё приложение.

## 0. Подключение (найти сокет → форвард → запуск)

Debug-сборка открывает `@webview_devtools_remote_<pid>`. PID (а значит сокет) **меняется при каждом
рестарте приложения** — всегда пере-резолви перед использованием.

```bash
D=<device-id>                                  # adb -s <id>; ⟪ADAPT: реальный девайс или emulator-5554⟫
sock=$(adb -s $D shell "cat /proc/net/unix" 2>/dev/null | grep -io "webview_devtools_remote_[0-9]*" | head -1)
adb -s $D forward --remove tcp:9222 2>/dev/null
adb -s $D forward tcp:9222 localabstract:$sock
curl -s http://127.0.0.1:9222/json/list | python3 -c "import json,sys;print([p['url'][:60] for p in json.load(sys.stdin)])"
```

CDP-скрипты гоняй как ESM `.mjs` из **папки задачи** (`tasks/<слаг>/evidence/`) и там же держи файл
состояния (ключи тестовых кошельков, токены): без него тем же пользователем не войти, а сценарий не
повторить. Не клади их во фронт-репо и во временную папку сессии, не удаляй до конца задачи, **в git не
коммить**. `WebSocket` и `fetch` в Node ≥ 22 встроенные; сторонние пакеты (напр. библиотеку подписи
кошелька) бери из фронт-репо по абсолютному пути (`import(resolve(FRONT, 'node_modules/<pkg>/…'))`) — ESM
резолвит пакеты от каталога самого файла, не от cwd. `Date.now()`/`Math.random()` тут допустимы (обычный
node, не workflow).

## 1. Минимальный CDP-клиент (переиспользуется каждым рецептом)

```js
const pages = await (await fetch('http://127.0.0.1:9222/json/list')).json();
const pg = pages.find(p => p.type === 'page' && p.url.includes('⟪ADAPT: stage-хост, напр. stage.example⟫') && p.webSocketDebuggerUrl);
const ws = new WebSocket(pg.webSocketDebuggerUrl);   // встроенный WebSocket Node ≥ 22
let id = 0; const pend = new Map();
const send = (m, p = {}) => new Promise((r, j) => { const i = ++id; pend.set(i, { r, j }); ws.send(JSON.stringify({ id: i, method: m, params: p })); });
ws.onmessage = e => { const m = JSON.parse(e.data); if (m.id && pend.has(m.id)) { const { r, j } = pend.get(m.id); pend.delete(m.id); m.error ? j(new Error(JSON.stringify(m.error))) : r(m.result); } };
await new Promise((r, j) => { ws.onopen = r; ws.onerror = j; });
await send('Runtime.enable');
```

## 2. Runtime eval (DOM / роут / консоль)

```js
const r = await send('Runtime.evaluate', { expression: `(function(){ return { path: location.pathname, txt: (document.body.innerText||'').slice(0,80) }; })()`, returnByValue: true });
console.log(JSON.stringify(r.result.value));
```

Маркер-«переживёт ли reload» — доказывает, перезагрузилась ли страница: поставь `window.__m = 'x'`, после
действия прочитай `String(window.__m)`; `null` = JS-контекст был уничтожен (страница перезагрузилась).

## 3. Bridge call (нативные методы, которые может попросить страница)

Нативный объект-инъекция — `⟪ADAPT: appMethodRunner⟫`. Вызывай ровно как страница — это по-настоящему
задействует `onShowFileChooser`/main-thread dispatch и т.д. `execute` → boolean (принято);
`executeWithResult` → JSON-конверт `{type:'ok'|'error', data}`.

```js
const call = async (fn, method, params = {}) => (await send('Runtime.evaluate', {
  expression: `(function(){try{return {ret: String(appMethodRunner.${fn}(${JSON.stringify(method)}, ${JSON.stringify(JSON.stringify(params))}))};}catch(e){return {err:String(e)}}})()`,
  returnByValue: true,
})).result.value;
// fire-and-forget: await call('execute', 'open-share-dialog', { text_to_share: 'x' })
// запрос/ответ:     await call('executeWithResult', 'encrypted_storage_get', { name: '<key>' })
// НИКОГДА не печатай расшифрованные секреты — проверяй только type==='ok' и длину.
```

## 4. Вход тестовым пользователем (temp-wallet, без ввода)

Вход приложения хранится **нативно**, в хранилище моста (⟪ADAPT: ключ записи входа в хранилище моста и
файл на устройстве, где оно лежит⟫) — запись «режима моста», с токеном обновления и идентификатором
сессии. Запись в `localStorage` — это режим браузера: приложение с живым входом её не замечает и продолжает
работать под прежним аккаунтом, а холодный старт после неё показывает гостя.

1. **Сессия** — через API, по рецепту `../../delivery_qa_smoke/references/auth-scenario.md` (Путь 1;
   первоисточник — e2e-фикстура входа фронт-репо). Устройству нужен **свой** вход тем же тестовым
   пользователем: токен, общий с окном браузера, отзовётся при ротации.
2. **Чужой вход на устройстве** (владельца) сначала сохрани в файл в папке задачи — в конце вернёшь его
   той же записью в хранилище моста. В файле токены: не коммить и не печатай.
3. **Запиши вход и перезагрузи страницу** (`call` — из §3; имена методов моста — из репо нативного шелла):

```js
const BKEY = '⟪ADAPT: ключ записи входа в хранилище моста⟫';
const GET = '⟪ADAPT: метод моста «прочитать из хранилища»⟫', SET = '⟪ADAPT: метод моста «записать в хранилище»⟫';
const bridge = async (method, params) => JSON.parse((await call('executeWithResult', method, params)).ret);
const saved = await bridge(GET, { name: BKEY });          // шаг 2: значение записи → в файл
// s — ответ ручки входа стенда (токен доступа, токен обновления, срок, идентификатор сессии, id пользователя)
const cred = { /* ⟪ADAPT: запись входа в формате вашего клиента для режима моста — токены, срок, идентификатор сессии, id пользователя⟫ */ };
await bridge(SET, { name: BKEY, value: JSON.stringify(cred) });
await send('Runtime.evaluate', { expression: `localStorage.removeItem(${JSON.stringify('⟪ADAPT: ключ записи входа режима браузера в localStorage⟫')})` });
await send('Page.enable'); await send('Page.reload', {});
// сверка: кто вошёл на самом деле — прочитай запись обратно
const back = JSON.parse((await bridge(GET, { name: BKEY })).data.value);
console.log('USER_ID=' + back.userId);   // ⟪ADAPT: путь к id пользователя в записи⟫; id отдай человеку, если проверке нужно состояние аккаунта (KYC и т.п.)
```

4. **Сверь пользователя до любых нажатий** — id из прочитанной записи или из профиля в приложении должен
   совпасть с ожидаемым. Нажатие в чужом аккаунте — это действие в чужом аккаунте.
5. **Сохранился ли вход** проверяй холодным стартом (`am force-stop` + запуск): перезагрузка страницы
   запись на диск не проверяет.
6. **Ссылки в приложение открывай интентом**, не `Page.navigate` на голый адрес:
   `adb shell am start -a android.intent.action.VIEW -c android.intent.category.BROWSABLE -d '⟪ADAPT: app://open?dl_id=<route>⟫' <pkg>`
   (пакет обязателен, если схему слушают две сборки). Клиент узнаёт приложение по служебным параметрам
   адреса (⟪ADAPT: признак приложения в строке запроса⟫); переход по адресу без них переводит клиент в
   режим браузера — и вход «не сохраняется».

**Чистый гость — без `pm clear`.** `pm clear` безвозвратно стирает всё: вход владельца, его данные и
входы, отложенные для возврата. На устройстве, где есть чужие данные: останови приложение и перенеси
каталоги данных (`shared_prefs app_webview files databases no_backup cache` и прочие каталоги данных
приложения) через `adb shell run-as <pkg> mv …` в отдельную папку — запуск даёт чистое состояние, ключи
Keystore целы; в конце свои каталоги удали, отложенные верни. `pm clear` — только на своём эмуляторе.

**Касания.** После `scrollIntoView` список ещё едет: координаты меряй после остановки прокрутки и сверяй
цель с `document.elementFromPoint(x, y)` — иначе касание уходит в соседнюю строку или в кнопку под
открытой формой. Кнопки, которые открывают сделку или двигают деньги, агент не нажимает
(`../../delivery_qa_smoke/references/test-data.md` § «Деньги на стейдже»).

## 5. Форсировать сетевую загрузку документа (обойти HTTP-кэш / ServiceWorker)

Обычный reload может отдать документ из кэша (ServiceWorker'а обычно нет — проверь). Чтобы верхний
документ пошёл по сети (напр. чтобы прокси подменил статус):

```js
await send('Runtime.evaluate', { expression: `(async()=>{try{const rs=await navigator.serviceWorker.getRegistrations();await Promise.all(rs.map(x=>x.unregister()));}catch(e){}try{const ks=await caches.keys();await Promise.all(ks.map(k=>caches.delete(k)));}catch(e){}})()`, awaitPromise: true, returnByValue: true });
// адрес бери целиком из location.href — со служебными параметрами строки запроса, иначе клиент уйдёт в режим браузера
const here = (await send('Runtime.evaluate', { expression: 'location.href', returnByValue: true })).result.value;
await send('Page.enable'); await send('Page.navigate', { url: here });
```

## Грабли (полный каталог — в mobile-harness.md)

- Форвард умирает при рестарте приложения (сокет = PID) → пере-резолви `webview_devtools_remote_<pid>`.
- `connectOverCDP` не поддержан на новом WebView → только сырой websocket.
- `Fetch.fulfillRequest` (CDP-подмена 5xx) **не** триггерит нативный `onReceivedHttpError` → бесполезен
  для теста нативных экранов ошибок; нужен реальный сетевой прокси (а он — системный CA, см. harness).
- Старый WebView эмулятора не тянет SPA → CDP цепляется, но страница = net-error/сплэш; native-краши
  тестируй через `am start`.
