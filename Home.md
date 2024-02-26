- [Setting up OctoPrint on Windows](https://community.octoprint.org/t/setting-up-octoprint-on-windows/383)
- [Plugin Tutorial](https://docs.octoprint.org/en/master/plugins/gettingstarted.html)


Run CotoPrint:
```
cd C:\devel\OctoPrint
.\venv\Scripts\activate
octoprint serve
```

**In the browser:** http://localhost:5000/#temp

Install OctoPrint

```
$ cd ~/devel
$ git clone https://github.com/OctoPrint/OctoPrint
$ cd OctoPrint
$ virtualenv venv
$ source venv/bin/activate
(venv) $ pip install -e '.[develop,plugins]'
(venv) $ octoprint --help
Usage: octoprint [OPTIONS] COMMAND [ARGS]...
```

Create and install a new plugin
```
cd C:\devel\OctoPrint
.\venv\Scripts\activate
octoprint dev plugin:new helloworld
cd OctoPrint-Helloworld
octoprint dev plugin:install
```

