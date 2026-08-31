<!doctype html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="robots" content="noindex, nofollow">
<meta name="referrer" content="no-referrer-when-downgrade">
<title>Открыть в браузере</title>
<style>
  :root {
    --bg: #0f1115;
    --card: #191c23;
    --text: #f2f4f8;
    --muted: #a3abba;
    --accent: #3b82f6;
    --accent-text: #ffffff;
    --border: #2b303b;
  }
  @media (prefers-color-scheme: light) {
    :root {
      --bg: #f4f6fa; --card: #ffffff; --text: #14171f;
      --muted: #5b6373; --border: #e2e6ee;
    }
  }
  * { box-sizing: border-box; }
  body {
    margin: 0; min-height: 100vh; padding: 24px;
    display: flex; align-items: center; justify-content: center;
    background: var(--bg); color: var(--text);
    font: 16px/1.5 -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Arial, sans-serif;
    -webkit-text-size-adjust: 100%;
  }
  main {
    width: 100%; max-width: 420px; padding: 28px 24px;
    background: var(--card); border: 1px solid var(--border); border-radius: 16px;
  }
  h1 { margin: 0 0 8px; font-size: 21px; line-height: 1.3; }
  p { margin: 0 0 16px; color: var(--muted); }
  .btn {
    display: block; width: 100%; padding: 14px 18px; margin-bottom: 10px;
    border: 1px solid transparent; border-radius: 12px;
    font-size: 16px; font-weight: 600; text-align: center; text-decoration: none;
    cursor: pointer; -webkit-tap-highlight-color: transparent;
  }
  .btn-primary { background: var(--accent); color: var(--accent-text); }
  .btn-secondary { background: transparent; color: var(--text); border-color: var(--border); }
  .btn:focus-visible { outline: 3px solid var(--accent); outline-offset: 2px; }
  .url {
    display: block; margin: 4px 0 16px; padding: 12px; overflow-wrap: anywhere;
    background: var(--bg); border: 1px solid var(--border); border-radius: 10px;
    color: var(--muted); font-family: ui-monospace, SFMono-Regular, Menlo, monospace; font-size: 13px;
  }
  ol { margin: 0 0 16px; padding-left: 22px; color: var(--muted); }
  li { margin-bottom: 6px; }
  [hidden] { display: none !important; }
  .status { min-height: 20px; margin: 0; font-size: 14px; color: var(--muted); }
</style>
</head>
<body>
<main>
  <h1 id="title">Откройте страницу в браузере</h1>
  <p id="lead">Встроенный браузер приложения ограничивает работу этой страницы. Нажмите кнопку ниже, чтобы продолжить в обычном браузере.</p>

  <a id="open" class="btn btn-primary" href="#" rel="noopener noreferrer" target="_blank">Открыть в браузере</a>

  <div id="ios-hint" hidden>
    <p>Если кнопка не сработала, откройте вручную:</p>
    <ol>
      <li>Нажмите кнопку меню в правом нижнем углу (три точки или стрелка).</li>
      <li>Выберите «Открыть в Safari» либо «Открыть в браузере».</li>
    </ol>
  </div>

  <div id="manual" hidden>
    <p>Или скопируйте ссылку и вставьте её в адресную строку браузера:</p>
    <code class="url" id="url-text"></code>
    <button id="copy" class="btn btn-secondary" type="button">Скопировать ссылку</button>
  </div>

  <p class="status" id="status" role="status" aria-live="polite"></p>

  <noscript>
    <p><a id="ns" href="https://dzen.ru/kitayskiekoreyskiedoramy" rel="noopener noreferrer">Продолжить</a></p>
  </noscript>
</main>

<script>
(function () {
  "use strict";

  /* ------------------------------------------------------------------
     Настройка: единственное, что нужно поменять.
     Адрес задаётся константой, а не параметром URL, чтобы страница
     не превратилась в открытый редирект.
  ------------------------------------------------------------------ */
  var TARGET_URL = "https://dzen.ru/kitayskiekoreyskiedoramy";

  // Пробовать выход автоматически при загрузке (на Android работает надёжнее).
  var AUTO_TRY = true;

  var ua = navigator.userAgent || "";
  var isAndroid = /Android/i.test(ua);
  var isIOS = /iPhone|iPad|iPod/i.test(ua) ||
              (navigator.platform === "MacIntel" && navigator.maxTouchPoints > 1);

  // Встроенные браузеры: VK (Android и iOS), Instagram, Facebook, OK, TikTok, WeChat, Telegram.
  var inAppRe = /VKAndroidApp|VKClient|com\.vk\.|VKMessenger|FBAN|FBAV|FB_IAB|Instagram|OKApp|ru\.ok\.|TikTok|BytedanceWebview|MicroMessenger|Line\/|Telegram/i;
  var isInApp = inAppRe.test(ua);

  var openBtn = document.getElementById("open");
  var manual = document.getElementById("manual");
  var iosHint = document.getElementById("ios-hint");
  var status = document.getElementById("status");
  var urlText = document.getElementById("url-text");
  var copyBtn = document.getElementById("copy");
  var ns = document.getElementById("ns");

  urlText.textContent = TARGET_URL;
  if (ns) { ns.href = TARGET_URL; }

  /* Android: intent:// с action VIEW и category BROWSABLE отдаёт ссылку
     системному обработчику, то есть браузеру по умолчанию.
     S.browser_fallback_url страхует случай, когда обработчика нет. */
  function androidIntentUrl(url) {
    var scheme = url.slice(0, url.indexOf(":"));
    var rest = url.slice(url.indexOf("://") + 3);
    return "intent://" + rest +
      "#Intent;scheme=" + scheme +
      ";action=android.intent.action.VIEW" +
      ";category=android.intent.category.BROWSABLE" +
      ";S.browser_fallback_url=" + encodeURIComponent(url) +
      ";end";
  }

  /* iOS: системного intent нет. Схема x-safari-https:// обрабатывается
     самим Safari и в части webview срабатывает; гарантий нет, поэтому
     дальше показываем инструкцию и копирование ссылки. */
  function iosSafariUrl(url) {
    return "x-safari-" + url;
  }

  function escapeUrl() {
    if (isAndroid) { return androidIntentUrl(TARGET_URL); }
    if (isIOS) { return iosSafariUrl(TARGET_URL); }
    return TARGET_URL;
  }

  function go() {
    var url = escapeUrl();
    var left = false;

    function onHide() { left = true; }
    document.addEventListener("visibilitychange", onHide, { once: true });
    window.addEventListener("pagehide", onHide, { once: true });

    try {
      window.location.href = url;
    } catch (err) {
      window.location.href = TARGET_URL;
    }

    // Если через 1.2 с мы всё ещё здесь, выход не удался: даём ручные пути.
    window.setTimeout(function () {
      if (left || document.visibilityState === "hidden") { return; }
      manual.hidden = false;
      if (isIOS) { iosHint.hidden = false; }
      status.textContent = "Не удалось переключить браузер автоматически.";
    }, 1200);
  }

  copyBtn.addEventListener("click", function () {
    function done(ok) {
      status.textContent = ok
        ? "Ссылка скопирована. Вставьте её в браузере."
        : "Скопировать не удалось, выделите ссылку вручную.";
    }
    if (navigator.clipboard && navigator.clipboard.writeText) {
      navigator.clipboard.writeText(TARGET_URL).then(function () { done(true); },
                                                     function () { done(false); });
      return;
    }
    // Фолбэк для старых webview без Clipboard API.
    var area = document.createElement("textarea");
    area.value = TARGET_URL;
    area.setAttribute("readonly", "");
    area.style.position = "fixed";
    area.style.opacity = "0";
    document.body.appendChild(area);
    area.select();
    area.setSelectionRange(0, TARGET_URL.length);
    var ok = false;
    try { ok = document.execCommand("copy"); } catch (err) { ok = false; }
    document.body.removeChild(area);
    done(ok);
  });

  openBtn.setAttribute("href", TARGET_URL);
  openBtn.addEventListener("click", function (event) {
    event.preventDefault();
    status.textContent = "Открываю браузер...";
    go();
  });

  if (!isInApp) {
    // Обычный браузер: незачем ничего обходить, ведём сразу.
    document.getElementById("title").textContent = "Переходим...";
    document.getElementById("lead").textContent = "Если ничего не произошло, нажмите кнопку ниже.";
    window.location.replace(TARGET_URL);
    return;
  }

  if (isIOS) { iosHint.hidden = false; }
  manual.hidden = !(isIOS);

  if (AUTO_TRY) { go(); }
})();
</script>
</body>
</html>
