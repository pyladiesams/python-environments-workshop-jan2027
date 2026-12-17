# Part 3 — VS Code and Jupyter

**Goal:** Select the correct interpreter in VS Code, then discover how a notebook's selected kernel affects which packages it can import.

**Before you begin:** Complete [Part 2](02-recreate-and-recover.md). Your application should work, `emoji` should be installed in `.venv`, and your external terminal should still have `.venv` activated. Open `01-venv-basics` directly as the VS Code workspace.

### 12. Select your Python interpreter in VS Code

Your application now works in the terminal. Let us make sure VS Code uses the same Python environment.

**1. Open the application**

In VS Code, open `app.py`.

**2. Select the interpreter**

- Open the Command Palette:
  - macOS: `Cmd+Shift+P`
  - Windows/Linux: `Ctrl+Shift+P`
- Search for **Python: Select Interpreter**.
- Select the `.venv` environment inside `01-venv-basics`.

**Cannot find `.venv` in the list?**

If VS Code does not automatically detect your virtual environment, you can select the Python executable manually.

**Option 1: Browse to the executable**

1. Select **Enter interpreter path → Find...**.
2. Navigate to your project folder (`01-venv-basics`).
3. Open the `.venv` folder you created in Part 1.
4. Select the Python executable:
   - **macOS/Linux:** `bin/python`
   - **Windows:** `Scripts/python.exe`

**Option 2: Paste the full executable path**

If you cannot find `.venv` in the file picker (it may be hidden on macOS/Linux), you can retrieve its full path:

1. In your external terminal, activate the virtual environment if it is not already active.
2. Run:

   ```bash
   python -c "import sys; print(sys.executable)"
   ```

3. Copy the path printed in the terminal.
4. In VS Code, select **Enter interpreter path**, then paste that path.

This is the same `sys.executable` command you used in Part 1 to identify which Python is running.

**Why does this matter?**

VS Code uses the selected Python interpreter for more than running code. Its Python analysis tools also use the selected environment to resolve imports. For example, if VS Code reports that `emoji` cannot be resolved, selecting the correct `.venv` interpreter may make the warning disappear.

Other development tools, such as test runners, may also depend on which interpreter or environment is selected.

**Checkpoint:** Does the selected interpreter point inside your project's `.venv` directory?

**3. Run the application**

With `app.py` open, select **Run Python File** using the play button in the editor.

**Expected result:**

```text
Python environments are 👍
```

**Checkpoint:**

- Did the application run successfully?
- Which Python executable did VS Code use?
- Is it the same environment you selected?

**Key idea:** VS Code has its own interpreter selection. It may differ from the Python used in your external terminal. If a package cannot be found, check the selected interpreter before reinstalling anything.

### Which Python runs your notebook?

Your Python script now works. But what happens when you run the same code in a Jupyter notebook?

**1. Prepare your environment**

Your project's `.venv` should still be activated in your external terminal from Step 11.

If you have opened a new terminal, activate it again using the instructions in Step 11 before you continue.

**Terminal:** Verify which Python is running:

```bash
python inspect_environment.py
```

**Checkpoint:** Does the executable path point inside `01-venv-basics/.venv`?

Install Jupyter kernel support:

```bash
python -m pip install ipykernel
```

**2. Open the notebook**

Open `environment_check.ipynb` in VS Code.

Look at the kernel selector in the upper-right corner.

**3. Select a different Python environment**

**If another Python environment is available:** Select it and run the cell. Observe which Python is executing the code and whether `emoji` is available.

**If no suitable alternative is available:** Follow the instructor's mismatch demonstration, then select your project's `.venv` and verify that the notebook works.

Run the notebook cell.

- Which Python executable is being used?
- Does the `emoji` import succeed?
- Why might it fail?

_If the import succeeds, that environment may already have `emoji` installed. The interpreter path is still worth inspecting._

**4. Fix the problem**

Use the kernel selector to choose the `.venv` inside `01-venv-basics`.

Run the same cell again.

- What changed?
- Did you need to reinstall `emoji`?

**Key takeaway:** A Jupyter notebook executes code using its selected kernel. In VS Code, you can select the Python environment that kernel uses. This may differ from the interpreter in your terminal.

### What you have learned

You have now practiced how to:

- Identify which Python is running your code.
- Create and activate an isolated environment.
- Install and verify project dependencies.
- Recreate an environment from `requirements.txt`.
- Diagnose and recover from an interpreter mismatch.
- Select the interpreter in VS Code and the kernel for a Jupyter notebook.

When you encounter an environment-related problem, remember:

**Inspect → Change → Inspect**

Start by asking: **Which Python is actually running my code, and where are its packages installed?**

---

## Part 3 checkpoint — Stop here

`app.py` should run through VS Code's **Run Python File** action using the selected `.venv`. The notebook should also run successfully after selecting the project's `.venv` as its kernel.

**Stop here.** Return to the workshop presentation for the group checkpoint. Exercise 1 is complete. Continue to **Exercise 2 — uv** only when the instructor introduces it.
