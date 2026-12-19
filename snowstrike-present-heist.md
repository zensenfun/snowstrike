\--- snowstrike_present_heist.html +++ snowstrike_present_heist.html @@ -3,6 +3,17 @@ <head> <meta charset="UTF-8" /> <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />

* <meta name="theme-color" content="#04122e" />
* <meta name="apple-mobile-web-app-capable" content="yes" />
* <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
* <meta name="apple-mobile-web-app-title" content="SnowStrike" />
* <link rel="manifest" href="./manifest.json" />
* <script>
* if ('serviceWorker' in navigator) {
* ```
   window.addEventListener('load', () => {
  ```
* ```
     navigator.serviceWorker.register('./sw.js').catch(() => {});
  ```
* ```
   });
  ```
* }
* </script> <title>SnowStrike: Present Heist</title> <script src="https://cdn.tailwindcss.com"></script> <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>