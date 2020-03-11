### create new virtual env for starlette
```
mkdir project && cd project
python3 -m venv venv
. venv/bin/activate
python -m pip install pip-tools
echo starlette >> requirements.in
echo uvicorn >> requirements.in
pip-compile requirements.in > requirements.txt
python -m pip install -r requirements.txt
```