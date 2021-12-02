# Description

Provide a web-interface where the user can monitor status of RP Music Server (using a browser), like disks health and usage and activate certain actions like shutdown, reboot or update software. This interface is basically a front-end for the RP Music Server API. Interface is kept as simple as possible, purely functional.

ALL api-calls (info or commands) must be handled by this web-interface.

# Technical

Webserver is based on flask, see https://github.com/markbaaijens/web-demo for inspiration.

# Extra
* use folder static for images. css-files etc.
* Use flask-function `url_for` to find the function/url instead of hardcoding
  * "{{ url_for('<view-function>') }}"
  * "{{ url_for('<view-function>, parameter=x') }}"
* do not use a seperate web-server for API but instead reference the underlying function directly