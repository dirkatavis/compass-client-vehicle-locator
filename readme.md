# Compass Client — Vehicle Locator

A client implementation built on the [Compass Framework](https://github.com/dirkatavis/compass-framework).

---

## Prerequisites

- Python 3.10+
- Access to the Compass Framework repository
- Git

---

## Getting Started

### 1. Clone this repo
```bash
git clone https://github.com/dirkatavis/compass-client-vehicle-locator.git
cd compass-client-vehicle-locator
```

### 2. Create and activate a virtual environment
```bash
python -m venv .venv

# Windows
.venv\Scripts\activate

# Mac/Linux
source .venv/bin/activate
```

### 3. Install the Compass Framework
```bash
# Local development
pip install -e C:\Temp\Code\Compass_Framework

# Or from git (once published)
# pip install git+https://github.com/dirkatavis/compass-framework.git@v1.0.0
```

### 4. Install pytest
```bash
pip install pytest
```

### 5. Validate your environment
Run this before writing any code — it confirms your setup is correct:
```bash
pytest tests/test_install_validation.py -v
```

A passing run looks like this:
```
PASSED tests/test_install_validation.py::TestPackageInstall::test_compass_core_importable
PASSED tests/test_install_validation.py::TestPackageInstall::test_compass_core_version
PASSED tests/test_install_validation.py::TestPackageInstall::test_certified_classes_available
PASSED tests/test_install_validation.py::TestPackageInstall::test_public_surface_not_leaking
PASSED tests/test_install_validation.py::TestDependencies::test_selenium_installed
PASSED tests/test_install_validation.py::TestDependencies::test_webdriver_manager_installed
PASSED tests/test_install_validation.py::TestDependencies::test_python_version
PASSED tests/test_install_validation.py::TestCLITools::test_compass_inventory_entry_point
PASSED tests/test_install_validation.py::TestCLITools::test_compass_inventory_callable
PASSED tests/test_install_validation.py::TestEnvironment::test_running_in_venv
PASSED tests/test_install_validation.py::TestEnvironment::test_no_debug_env_vars_in_production
```

If any test fails, the output will tell you exactly what to fix.

---

## Project Structure
```
compass-client-vehicle-locator/
├── .venv/                        # Virtual environment (never commit)
├── tests/
│   └── test_install_validation.py  # Run this first
├── vehicle_locator/              # Client implementation
│   ├── __init__.py
│   └── main.py
├── requirements.txt
└── README.md
```

---

## CLI Tools

Once Compass is installed, the following commands are available in your terminal:
```bash
# Export the Compass API inventory to CSV
compass-inventory --out my_report.csv
```

---

## Compass Framework — Certified Public API

This client uses only the certified public surface of Compass:
```python
from compass_core import (
    DriverFactory,
    Navigator,
    VehicleLookupFlow,
    WorkflowManager,
    # ... see compass-inventory for full list
)
```

Internal framework classes are not exposed. If your IDE suggests
anything not on the certified list, do not use it — it is subject
to change without notice.

---

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| `ModuleNotFoundError: compass_core` | Run `pip install -e <path to framework>` |
| `compass-inventory not found` | Reinstall compass-core, check `.venv` is active |
| `Python 3.10+ required` | Upgrade Python, avoid Microsoft Store version |
| Validation tests failing | Read the pytest output — each test has a fix message |
```

---

Two files to commit to the client repo right now:
```
[⬜] README.md               ← this file
[⬜] tests/test_install_validation.py   ← from previous message
[⬜] tests/__init__.py       ← empty, needed for pytest discovery
[⬜] .gitignore