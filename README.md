#Module 14
Assignment-Complete BREAD Functionality for Calculations

Dockerhub URL: 
https://hub.docker.com/r/ayusifu/assignment14

## Installation Instructions
```bash
git clone <git@github.com:Arafatyu/assignment14.git>
cd assignment14
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
playwright install
```
## Running the Application
```bash
docker compose up --build
http://localhost:8000/
```
## Run Tests
```bash
playwright install chromium      # one-time browser download

pytest tests/unit -v --no-cov                    # unit tests
pytest tests/integration -v --no-cov             # integration tests
pytest tests/e2e/test_bread_ui.py -v --no-cov    # Playwright BREAD E2E tests
pytest                                           # everything, with coverage
```