# Description

Provide a web-interface where the user can monitor status of RP Music Server (using a browser), like disks health and usage and activate certain actions like shutdown, reboot or update software. This interface is basically a front-end for the RP Music Server API. Interface is kept as simple as possible, purely functional.

ALL api-calls (info or commands) must be handled by this web-interface.

# Technical

Webserver is based on flask, see https://github.com/markbaaijens/web-demo for inspiration.