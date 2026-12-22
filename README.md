# GitHub Copilot Python labs (0–5)

Hands-on labs for developers learning GitHub Copilot in Visual Studio Code, using Python.

## What you need

- A GitHub account.
- A GitHub Copilot plan. Any individual plan (including Copilot Free and Copilot Student) or an organization plan works. See [Plans for GitHub Copilot](https://docs.github.com/en/copilot/get-started/plans).
- Visual Studio Code.
- Python 3.10 or later.
- Git.

Lab 00 helps you check and set up each of these.

## Start here

Read the labs on the labs site, [burak-mct.github.io/github-copilot-python-labs](https://burak-mct.github.io/github-copilot-python-labs/), in your browser next to VS Code. Opening a folder in VS Code then never closes the instructions. If the site isn't available, read the labs on your copy's page on github.com.

1. On [this repository's GitHub page](https://github.com/burak-mct/github-copilot-python-labs), select **Use this template** > **Create a new repository**. Give it a name, for example `copilot-python-labs`. You do all the labs in this copy.
2. In VS Code, open the Command Palette (**Ctrl+Shift+P**, macOS **⇧⌘P**) and run **Git: Clone**. Select your new repository and choose where to save it.
3. Complete both parts of Lab 00. They set up Git, a Python virtual environment (`.venv`) and GitHub Copilot.
4. Do labs 01–05 in order. For labs 02–05, select **File** > **New Window**, then in the new window select **File** > **Open Folder** and open that lab's `AccelerateDevGHCopilot` folder from your copy (see the table below). Open that folder, not the root of your copy.

Each lab's folder already contains the finished work from the previous lab. You don't need your own code from an earlier lab, so you can start any lab from a known state.

## Labs

Labs 02–05 use the same small Python library application. These diagrams give you a quick overview of what library staff can do and how the app stores its data.

### What library staff can do

![How the Library App works: find a member in three steps, then renew their membership, return or extend a book, or find and lend a book.](./Instructions/Labs/Media/library-app-how-it-works.svg)

### How the data is organized

The app stores records in JSON files rather than using a separate database server. The diagram shows the main record types and how their IDs link together.

![What the Library App keeps track of: authors, books, book copies, members, and loans, and how they link together.](./Instructions/Labs/Media/library-app-what-it-stores.svg)

| Lab | Instructions | Time | Folder to open in VS Code |
|---|---|---|---|
| 00a | [Configure your lab environment](Instructions/Labs/LAB_AK_00_configure_lab_environment_py.md) | 30 min | The root folder of your copy |
| 00b | [Enable GitHub Copilot in Visual Studio Code](Instructions/Labs/LAB_AK_00_enable_github_copilot_in_visual_studio_code.md) | 10 min | The root folder of your copy |
| 01 | [Examine GitHub Copilot settings and user interface features](Instructions/Labs/LAB_AK_01_examine_settings_interface.md) | 25 min | A new folder you create in the lab |
| 02 | [Analyze and document code using GitHub Copilot](Instructions/Labs/LAB_AK_02_analyze_document_code_py.md) | 20 min | [`LabFiles/02-python-analyze-document-code/AccelerateDevGHCopilot`](https://github.com/burak-mct/github-copilot-python-labs/tree/main/LabFiles/02-python-analyze-document-code/AccelerateDevGHCopilot) |
| 03 | [Develop code features using GitHub Copilot](Instructions/Labs/LAB_AK_03_develop_code_features_py.md) | 60 min | [`LabFiles/03-python-develop-code-features/AccelerateDevGHCopilot`](https://github.com/burak-mct/github-copilot-python-labs/tree/main/LabFiles/03-python-develop-code-features/AccelerateDevGHCopilot) |
| 04 | [Develop unit tests using GitHub Copilot](Instructions/Labs/LAB_AK_04_develop_unit_tests_pytest.md) | 25 min | [`LabFiles/04-python-develop-unit-tests-pytest/AccelerateDevGHCopilot`](https://github.com/burak-mct/github-copilot-python-labs/tree/main/LabFiles/04-python-develop-unit-tests-pytest/AccelerateDevGHCopilot) |
| 05 | [Refactor existing code using GitHub Copilot](Instructions/Labs/LAB_AK_05_refactor_improve_existing_code_py.md) | 30 min | [`LabFiles/05-python-refactor-improve-existing-code/AccelerateDevGHCopilot`](https://github.com/burak-mct/github-copilot-python-labs/tree/main/LabFiles/05-python-refactor-improve-existing-code/AccelerateDevGHCopilot) |

## Source

The labs come from Microsoft's [mslearn-github-copilot-dev](https://github.com/MicrosoftLearning/mslearn-github-copilot-dev) repository (MIT licence). They include the fixes from [pull request #79](https://github.com/MicrosoftLearning/mslearn-github-copilot-dev/pull/79), which updates the outdated parts of labs 0–5. Only the Python labs are kept here.
