# Jenkins Python CI Demo

A small Python project that demonstrates a GitHub-to-Jenkins CI pipeline. A push to `main` should trigger Jenkins to build the project and run its tests.

## Files

- `main.py`: adds two numbers
- `test_main.py`: tests the addition function
- `Jenkinsfile`: Jenkins Pipeline definition
- `requirements.txt`: pytest dependency

## Run locally

```bash
python -m pip install -r requirements.txt
python -m pytest -q
