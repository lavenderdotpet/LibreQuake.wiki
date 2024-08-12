To locally build LibreQuake you will need the following tools available

- Python3 - https://www.python.org/downloads/
- Qpakman - https://github.com/bunder/qpakman
- Fteqcc - https://www.fteqcc.org
- Ericsw tools - https://github.com/ericwa/ericw-tools

Make sure all the tools are available in your PATH <https://en.wikipedia.org/wiki/PATH_(variable)> and can be called from anywhere

When everything is set up you need a checkout of the LibreQuake repository and in the main directory you run

```shell
python build.py
```

The script will complain if some of the tools are missing otherwise it will got through the full process of a release build.