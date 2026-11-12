# setup
## create project and pin to python version
uv init --no-package --python 3.13 asteroids
cd asteroids

## create virtual environment and activate
uv venv
source .venv/bin/activate

## add libraries
uv add pygame==2.6.1

## test 
uv run -m pygame

## run
uv run main.py
