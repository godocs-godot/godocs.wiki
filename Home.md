Welcome to the Godocs wiki!

This page is a temporary place where a step by step of commands showing how the Godocs package can be currently used to generate documentation is available.

Those commands mentioned are right below:

```bash
git clone ../locker

python -m venv .venv

.venv/Scripts/activate

pip install sphinx

sphinx-quickstart
> y
> locker
> Daniel (nadjiel) Sousa
> 1.1.2
> en

pip install ../godocs/dist/godocs-0.0.1-py3-none-any.whl

# Open Godot project at least once

godot_v4.3 --headless --doctool docs_source --no-docbase --gdscript-docs res://addons/locker

godocs construct jinja docs_source source

sphinx-build -M html source build
```
