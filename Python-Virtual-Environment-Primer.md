# Python Virtual Environment Primer (Windows, macOS, Linux)

This guide helps you create and activate an isolated Python environment using `venv` on **Windows**, **macOS**, and **Linux**.

---

## ✅ Prerequisites

- **Python 3.x** installed (preferably 3.6+)
- `venv` module is included by default with Python 3.3+
- Verify your installation:
  ```bash
  python --version     # or python3 --version
  ```

---

## 1. Create a Virtual Environment

Open a terminal or command prompt in your project directory and run:

### 💻 Windows
```bash
python -m venv venv
```

### 🍎 macOS / 🐧 Linux
```bash
python3 -m venv venv
```

This creates a subdirectory called `venv/` that contains the isolated Python interpreter and dependencies.

---

## 2. Activate the Virtual Environment

### 💻 Windows (Command Prompt)
```cmd
venv\Scripts\activate
```

### 💻 Windows (PowerShell)
```powershell
venv\Scripts\Activate.ps1
```

> **Note:** If you get an execution policy error in PowerShell, run:
> ```powershell
> Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
> ```

### 🍎 macOS / 🐧 Linux
```bash
source venv/bin/activate
```

When activated, your shell prompt will prefix with `(venv)`.

---

## 3. Use the Environment

Once the environment is active:

- Install packages with `pip`:
  ```bash
  pip install numpy pandas
  ```

- These packages will be isolated to the virtual environment.

---

## 4. Deactivate the Environment

When you're done working in the virtual environment, deactivate it:
```bash
deactivate
```

---

## 5. Optional Tips

### Check installed packages:
```bash
pip list
```

### Save your environment:
```bash
pip freeze > requirements.txt
```

### Recreate environment from file:
```bash
pip install -r requirements.txt
```

---

## Additional Notes

- You can safely delete the `venv/` folder to remove the environment.
- IDEs like **VS Code** automatically detect and use the `venv` if placed in your project folder.
- For project-based work, it's good practice to include the `venv/` folder in your `.gitignore`.
