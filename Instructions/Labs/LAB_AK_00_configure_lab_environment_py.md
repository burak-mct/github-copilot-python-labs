# Configure your lab environment for GitHub Copilot exercises

This lab takes about 30 minutes.

In this lab, you check your tools, get your own copy of the labs, and set up one Python environment that every lab uses.

You need:

- A GitHub account with access to GitHub Copilot.
- Git, Python 3.10 or later, and Visual Studio Code with the Python extension.

> **TIP**: Read the labs on the <a href="https://burak-mct.github.io/github-copilot-python-labs/" target="_blank">labs site</a>, in your browser next to Visual Studio Code. From Lab 02 on, you open each lab's folder in a new Visual Studio Code window (**File** > **New Window**, then **File** > **Open Folder**), and the instructions stay open in your browser. If the site isn't available, read the labs on your copy's page on github.com.

Commands are given for Windows (PowerShell) and for macOS/Linux (bash or zsh). Keyboard shortcuts are given as Windows/Linux first, then macOS.

## Check your tools

1. Check that Git 2.40 or later is installed.

    Open a terminal and run:

    ```bash
    git --version
    ```

    If Git is missing or older, download it from <a href="https://git-scm.com/downloads" target="_blank">Download Git</a>. On Windows, you can also update an existing Git for Windows with:

    ```powershell
    git update-git-for-windows
    ```

1. Check that Python 3.10 or later is installed.

    Run:

    ```bash
    python --version
    ```

    > **NOTE**: The labs use the `python` command. If `python` isn't found, try `python3` on macOS or Linux, or `py` on Windows. Use that command until you activate your virtual environment later in this lab. After that, `python` works on every system.

    If Python is missing or older, download it from <a href="https://www.python.org/downloads/" target="_blank">Download Python</a>.

1. Check that Visual Studio Code and the Python extension are installed.

    If needed, download Visual Studio Code from <a href="https://code.visualstudio.com/download" target="_blank">Download Visual Studio Code</a>.

    In Visual Studio Code, open the Extensions view (**Ctrl+Shift+X**, macOS **⇧⌘X**), search for **Python**, and install the **Python** extension from Microsoft. It also installs the **Python Debugger** and **Pylance** extensions. Lab 02 uses the Python Debugger.

1. Check that you have a GitHub account and access to GitHub Copilot.

    Sign in at <a href="https://github.com/login" target="_blank">GitHub login</a>. If you don't have an account, select **Create an account** on that page.

    GitHub Copilot has individual plans (including Free and Student) and organization plans. Any of them works for these labs. If you don't have a plan yet, you can set up Copilot Free in the next lab, [Enable GitHub Copilot in Visual Studio Code](LAB_AK_00_enable_github_copilot_in_visual_studio_code.md).

    > **IMPORTANT**: Copilot Free is meant for learning and trying Copilot. It has a monthly allowance and only some features. If you use Copilot Free for other work, you might reach its limits before you finish the labs. Limits and features change over time. For the current details, see <a href="https://docs.github.com/copilot/get-started/plans" target="_blank">Plans for GitHub Copilot</a>.

## Set your Git name and email

Git adds your name and email to every commit you make. Set them once, with your own values.

1. Check the current values:

    ```bash
    git config --global user.name
    git config --global user.email
    ```

    If both commands print your own name and email, skip to the next section.

1. If a value is empty or wrong, set it. Replace the text in quotes with your own name and email:

    ```bash
    git config --global user.name "Your Name"
    git config --global user.email "you@example.com"
    ```

    > **TIP**: To keep your email private, use the `noreply` address that GitHub shows in your account's email settings.

## Get your copy of the labs

1. Create your own copy of this repository with **Use this template**. Follow the steps in [Start here](../../README.md#start-here).

    You work in your copy for all labs.

1. Clone your copy in Visual Studio Code.

    1. Open the Command Palette (**Ctrl+Shift+P**, macOS **⇧⌘P**).
    1. Run **Git: Clone**.
    1. Select **Clone from GitHub** and sign in if asked, then pick your copy. You can also paste your copy's URL (from the green **Code** button on GitHub).
    1. Choose a folder on your computer to clone into.
    1. When Visual Studio Code asks, select **Open** to open the cloned folder.

    The Explorer view now shows the root of your copy, with `Instructions`, `LabFiles`, `README.md` and `requirements.txt`.

1. Let Visual Studio Code find your Git repository from a lab folder.

    Each lab from Lab 02 on opens a folder inside your copy, but the Git repository is in the root of your copy. With this setting, the Source Control view shows your repository without asking.

    1. Open Settings (**Ctrl+,**, macOS **⌘,**).
    1. Search for `git.openRepositoryInParentFolders`.
    1. Set **Git: Open Repository In Parent Folders** to `always`.

## Set up your Python environment

You create one virtual environment, named `.venv`, in the root of your copy. All labs use it. Git ignores the `.venv` folder, so it never ends up in your commits.

1. Open a terminal in Visual Studio Code (**Ctrl+\`**, macOS **⌃\`**).

    The terminal opens in the root of your copy. Check that `requirements.txt` is listed when you run `ls`.

1. Create the virtual environment:

    ```bash
    python -m venv .venv
    ```

    If `python` isn't found, use `python3` on macOS or Linux, or `py` on Windows.

1. Activate the virtual environment.

    Windows (PowerShell):

    ```powershell
    .venv\Scripts\Activate.ps1
    ```

    macOS/Linux:

    ```bash
    source .venv/bin/activate
    ```

    The prompt now starts with `(.venv)`.

    > **NOTE**: On Windows, PowerShell might block the script with an error that says running scripts is disabled. Run this command once, then activate again:
    >
    > ```powershell
    > Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
    > ```

    > **IMPORTANT**: Don't go on until the prompt shows `(.venv)`. Installing packages outside the virtual environment can fail with an `externally-managed-environment` error on macOS and Linux, or change your system Python.

1. Install the packages the labs need:

    ```bash
    python -m pip install -r requirements.txt
    ```

    This installs pytest, the testing framework used in the labs. Check the installation:

    ```bash
    python -m pytest --version
    ```

    You should see `pytest 7` or a later version.

1. Select the virtual environment as the Python interpreter in Visual Studio Code.

    1. Open the Command Palette (**Ctrl+Shift+P**, macOS **⇧⌘P**).
    1. Run **Python: Select Interpreter**.
    1. Select the interpreter in `.venv`.

    The Python version in the Status Bar now shows your `.venv` environment. The terminal and the Testing view now use the same Python. New terminals that you open in Visual Studio Code activate `.venv` for you.

## Check your setup

Run the Lab 05 starter tests from the root of your copy:

```bash
python -m pytest -q LabFiles/05-python-refactor-improve-existing-code/AccelerateDevGHCopilot/library
```

The last line of the output starts with:

```text
23 passed
```

If you see `No module named pytest`, your virtual environment isn't active. Activate it again and rerun the command.

> **TIP**: Each time you open a new terminal outside Visual Studio Code, activate `.venv` again before you run Python commands.

Your environment is ready.

**Next:** [Enable GitHub Copilot in Visual Studio Code](LAB_AK_00_enable_github_copilot_in_visual_studio_code.md)
