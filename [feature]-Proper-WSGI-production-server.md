Werkzeug is now used as a WSGI-server for flask-containers. However, Werkzeug is not intended for produsction, giving poor performance under high load, multi-user scenarios. Better to use a proper solution like [Gunicorn](https://gunicorn.org/).

## Info
https://flask.palletsprojects.com/en/2.0.x/deploying/wsgi-standalone/