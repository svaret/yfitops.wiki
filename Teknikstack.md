# Gjort
* install brew
* brew install python3
* pip3 install flask
* export PATH=$PATH:/Users/pekr/Library/Python/3.8/bin


# Problem
pekr@Peters-MacBook-Pro yfitops % ./run-flask.sh
Usage: flask run [OPTIONS]
Try 'flask run --help' for help.

Error: While importing 'app', an ImportError was raised:

Traceback (most recent call last):
  File "/Users/pekr/Library/Python/3.8/lib/python/site-packages/flask/cli.py", line 218, in locate_app
    __import__(module_name)
  File "/Users/pekr/git/yfitops/app.py", line 3, in <module>
    import discogs_client
ModuleNotFoundError: No module named 'discogs_client'

pekr@Peters-MacBook-Pro yfitops %