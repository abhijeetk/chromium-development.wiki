* **Detecting (JS/Linter)error in the test** :

  - `src$ third_party/blink/web_tests/external/wpt/wpt lint third_party/blink/web_tests/external/wpt/css/css-flexbox/<test>.html`

* **Running test locally** :

  - `src$ python third_party/blink/tools/run_web_tests.py external/wpt/css/css-flexbox/canvas-dynamic-change.html --debug`

* **Testing it manuall**y :

  - `src/third_party/blink/web_tests/external/wpt$ python -m SimpleHTTPServer 9090`
  - `Open in browser : http://localhost:9090/css/css-flexbox/change-column-flex-width.html`