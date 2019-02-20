Instalando Markdown Server para distribuição de arquivos .md no lado servidor.

```console
$ git clone https://github.com/fabriciojf/markdown-server
$ cd markdown-server
$ apt-get install virtualenv
$ virtualenv .venv
$ source .venv/bin/activate
(.venv)

$ pip install -r requirements.txt
(.venv)

$ markdownserver
    Bottle v0.12.8 server starting up (using WSGIRefServer())...
    Listening on http://localhost:8009/
```