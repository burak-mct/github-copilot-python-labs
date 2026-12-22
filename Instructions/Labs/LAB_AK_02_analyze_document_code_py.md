# Analyze and document code using GitHub Copilot

This exercise takes about 20 minutes.

GitHub Copilot can help you understand and document a codebase by generating explanations and documentation. In this exercise, you use GitHub Copilot to analyze a codebase and generate documentation for the project.

> **IMPORTANT**: You need your own GitHub account with access to GitHub Copilot. Any Copilot plan works: individual plans (including Free and Student) and organization plans. See <a href="https://docs.github.com/en/copilot/get-started/plans" target="_blank">Plans for GitHub Copilot</a>.

## Before you start

- Complete [Configure your lab environment](LAB_AK_00_configure_lab_environment_py.md) and [Enable GitHub Copilot in Visual Studio Code](LAB_AK_00_enable_github_copilot_in_visual_studio_code.md).
- Open the lab folder in a new window: select **File** > **New Window**, then in the new window select **File** > **Open Folder** and open `LabFiles/02-python-analyze-document-code/AccelerateDevGHCopilot` from your copy. It contains the starter code for this lab.
- Select your `.venv` interpreter. VS Code might not list it, because `.venv` is in the root of your copy, outside the lab folder. Open the Command Palette (**Ctrl+Shift+P**, macOS **⇧⌘P**), run **Python: Select Interpreter**, select **Enter interpreter path...** > **Find...**, and pick `.venv\Scripts\python.exe` (Windows) or `.venv/bin/python` (macOS/Linux) in the root of your copy. If the dialog hides `.venv`, show hidden files (macOS **⇧⌘.**, Linux **Ctrl+H**).
- Open a new terminal (**Ctrl+Shift+\`**, macOS **⌃⇧\`**) and check that the prompt starts with `(.venv)`. If it doesn't, activate it: `..\..\..\.venv\Scripts\Activate.ps1` (Windows) or `source ../../../.venv/bin/activate` (macOS/Linux).
- Check that the Source Control view (**Ctrl+Shift+G**, macOS **⌃⇧G**) shows your copy's repository. If VS Code asks whether to open the Git repository in a parent folder, select **Always** or **Yes**. If the view shows an **Open Repository** button instead, select it.
- Run Python commands (tests and the app) from the **library** folder, and Git commands from the **AccelerateDevGHCopilot** folder. The terminal prompt shows the current folder. A new terminal opens in **AccelerateDevGHCopilot**, so run `cd library` before Python commands.

> **If a command fails**: Check the folder first. These messages mean that the terminal is in the wrong folder:
>
> - `ImportError: Start directory is not importable: 'tests'`
> - `can't open file '…/console/main.py'`
> - pytest says `no tests ran`
> - `error: pathspec '…' did not match any file(s) known to git`
>
> Run `cd library` (for Python commands) or `cd ..` (for Git commands), and then run the command again.

> **If Copilot's answer is different**: That's expected. Copilot's responses change from run to run. Check your result against the requirements in each step, not against the exact sample code. If the app or tests break, select **Undo** in the Chat view, or ask Copilot: `The tests now fail with <paste the error>. Fix it.` To start the lab again, run `git restore .` in the terminal from the `AccelerateDevGHCopilot` folder. This discards all your changes to files in that folder. It doesn't delete new files, so delete those yourself.

## Exercise scenario

You're a developer working in the IT department of your local community. The backend systems that support the public library were lost in a fire. Your team needs to develop a temporary project to help the library staff manage their operations until the system can be replaced. Your team chose GitHub Copilot to accelerate the development process.

Your colleague has developed an initial version of the library application, but due to time constraints, they haven't had a chance to document the code. You need to analyze the codebase and create documentation for the project.

This exercise includes the following tasks:

- Set up the library application in Visual Studio Code.
- Use GitHub Copilot to explain the library application codebase.
- Use GitHub Copilot to create a README.md file for the library application.

## Set up the library application in Visual Studio Code

Your colleague has developed an initial version of the library application. It's in the `AccelerateDevGHCopilot` folder that you opened in **Before you start**.

> **IMPORTANT**: Keep the **AccelerateDevGHCopilot** folder open as your workspace, not the root of your copy. Your copy holds the files for every lab, and many of them use the same file names. If the root is open, prompts that use **#codebase** can return results from other labs, and the test tools can find tests from other labs.

Use the following steps to check the library application:

1. In the Visual Studio Code Explorer view, verify the following project structure:

    ```plaintext
    AccelerateDevGHCopilot
    └── library
        ├── application_core
        ├── console
        ├── infrastructure
        └── tests
    ```

    If you see a **LabFiles** folder at the top instead, you opened the root of your copy. Select **File** > **Open Folder** and open the **AccelerateDevGHCopilot** folder.

1. Check that the tests pass.

    In the terminal, go to the **library** folder and run the tests:

    ```bash
    cd library
    python -m unittest discover tests
    ```

    The tests print a few status lines, such as `Running test_extend_loan_success...`. The last lines should be `Ran 4 tests` and `OK`.

## Use GitHub Copilot to explain the library application codebase

GitHub Copilot can help you to understand an unfamiliar codebase by generating explanations at the project, file, and code line levels.

### Analyze code using prompts in the Chat view

GitHub Copilot's Chat view includes a chat-based interface that allows you to interact with GitHub Copilot using natural language prompts. When evaluating an existing codebase for the first time, you can create prompts that generate an explanation at the workspace or project level, or at the code block or code line level. In this lab, you use these Chat view features:

- **#** mentions, such as **#codebase**, and attached files add context to your prompt.
- **/** commands, such as **/explain**, are shortcuts for common tasks.
- The agent picker sets how Copilot works: **Ask** answers questions, **Plan** plans changes, and **Agent** edits your files.

Use the following steps to complete this section of the exercise:

1. Ensure that the **AccelerateDevGHCopilot** folder is open in Visual Studio Code.

1. Open GitHub Copilot's Chat view.

    To open the Chat view, select the **Toggle Chat** button at the top of the Visual Studio Code window.

    ![Screenshot showing the Toggle Chat button at the top of the Visual Studio Code window.](./Media/m02-github-copilot-toggle-chat.png)

    You can also open the Chat view using the **Ctrl+Alt+I** keyboard shortcut (macOS **⌃⌘I**).

1. In the agent picker, select **Ask**. In the model picker, select **Auto**.

    > **NOTE**: You can use a different model if your plan allows it, but responses may differ from those shown in this exercise. Free-plan users have a limited number of monthly chat requests, so each prompt counts against your quota.

1. In the Chat view, enter a prompt that uses **#codebase** to include the full context of the codebase when generating a description of your code.

    For example, enter the following prompt in the Chat view:

    ```plaintext
    #codebase describe this project
    ```

    Context helps GitHub Copilot generate more relevant responses.

    > **TIP**: **#codebase** asks Copilot to search the whole workspace for the relevant code. Agents often do this on their own. **#codebase** makes it explicit.

1. Take a minute to compare GitHub Copilot's response with the actual project files.

    You should see a response that describes the four folders in the **library** folder:

    - **application_core**
    - **infrastructure**
    - **console**
    - **tests**

1. Use the Explorer view to expand the project folders.

1. Locate and then open the **console_app.py** file.

    The **console_app.py** file is located in the **library/console** folder.

1. Take a moment to review the code file.

1. Enter a prompt in the Chat view that generates a description of the **ConsoleApp** class in **console_app.py**.

    For example, enter the following prompt in the Chat view:

    ```plaintext
    #codebase How is the ConsoleApp class used?
    ```

    To see the other **#** mentions that you can use to add context, type **#** in the chat prompt box.

    > **NOTE**: GitHub Copilot considers your chat history and the code files you have open in Visual Studio Code when constructing a context for your prompt and generating a response.

1. Take a minute to verify the accuracy of GitHub Copilot's response.

    You should see a response that describes where the **ConsoleApp** class is defined and how it's used in the codebase. The response refers to the **console_app.py** and **main.py** files, often with line numbers.

1. Open the **main.py** file from the **library/console** folder and examine the code.

1. Enter a prompt in the Chat view that generates an explanation of the **main.py** file.

    For example, enter the following prompt in the Chat view:

    ```plaintext
    /explain #codebase Explain the main.py file
    ```

    > **TIP**: **/explain** is a built-in shortcut for explaining code. It might not appear in the list when you type **/** in the chat prompt box, but Copilot still recognizes it when you send the prompt. Typing **/** shows the other commands and skills that are available to you.

1. Take a minute to review the detailed response generated by GitHub Copilot.

    You should see a response that includes an overview and a breakdown that explains how the file is used within the application.

1. Close the **main.py** file.

### Improve chat responses by adding context

GitHub Copilot uses context to generate more relevant responses.

Opening files in the code editor is one way to establish context, but you can also add files to the Chat context using drag-and-drop operations or by using the **Add Context** button in the Chat view.

Use the following steps to complete this section of the exercise:

1. Expand the **library/infrastructure** folder.

1. Use a drag-and-drop operation to add the following files from the Explorer view to the Chat context: **json_data.py**, **json_loan_repository.py**, and **json_patron_repository.py**.

    GitHub Copilot uses the Chat Context to understand the code files that are relevant to your prompt. You can add files to the Chat context using drag-and-drop operations, or you can use the **Add Context** button in the Chat view.

    Instead of adding individual files manually, you can let Copilot find the right files from your codebase automatically. This can be useful when you don't know which files are relevant to your question.

    To let Copilot find the right files automatically, add **#codebase** to your prompt.

1. Enter a prompt in the Chat view that generates an explanation of the data access classes.

    For example, enter the following prompt in the Chat view:

    ```plaintext
    /explain how the data access classes work
    ```

1. Take a couple minutes to read through the response.

    You should see a response that describes each of the data access classes (**json_data.py**, **json_loan_repository.py**, and **json_patron_repository.py**) and how they work together to manage data access in the application. Key methods, such as **load_data**, **save_loans**, and **save_patrons**, should be mentioned in the response.

1. Take a minute to examine the JSON data files that are used to simulate library records.

    The JSON data files are located in the **library/infrastructure/Json** folder.

    The data files use ID properties to link entities. For example, each loan in **Loans.json** has a **PatronId** property that links to the patron in **Patrons.json** with the same **Id**. The JSON files contain data for authors, books, book items, patrons, and loans.

    The following diagram shows what each file keeps track of and how the records link together.

    ![What the Library App keeps track of: authors, books, book copies, members, and loans, and how they link together.](./Media/library-app-what-it-stores.svg)

    > **NOTE**: Notice that Author names, book titles, and patron names have been anonymized for the purposes of this training.

### Run the application

Running the application helps you understand the user interface, key features of the application, and how app components interact.

The following diagram shows what library staff can do in the application. The steps in this section walk you through part of it. You add the book search in Lab 03.

![How the Library App works: find a member in three steps, then renew their membership, return or extend a book, or find and lend a book.](./Media/library-app-how-it-works.svg)

Use the following steps to complete this section of the exercise:

1. Ensure that you have the **Explorer** view open.

1. To run the application in Visual Studio Code, open **library/console/main.py** in the editor, and then press **F5** (or select **Run** > **Start Debugging**). If you're prompted to select a debugger, select **Python Debugger**, and then select **Python File**.

    The application runs in the integrated terminal. You can also run the application without the debugger by running `python console/main.py` from the **library** folder.

    The following steps guide you through a simple use case.

1. At **Enter a string to search for patrons by name:**, type **One** and then press Enter.

    You should see a list of four matching patrons. **Patron One** is number 2 in the list.

    > **NOTE**: The patron search isn't case-sensitive, and it matches any part of the patron's name.

1. At **Enter your choice:**, type **2** and then press Enter.

    Entering **2** selects the second patron in the list, **Patron One**.

    You should see the patron's name and membership expiration date, followed by a list of book loans.

1. At **Enter your choice:**, type **1** and then press Enter.

    Entering **1** selects the first book loan in the list, **Book One**.

    You should see the book details, including the due date and **Returned: False**.

1. At **Enter your choice:**, type **r** and then press Enter.

    Entering **r** returns the book.

1. Verify that the message "Book was successfully returned." is displayed.

    The message "Book was successfully returned." should be followed by the book details. Returned books are marked with **Returned: True**.

1. At **Enter your choice:**, type **s** and then press Enter to begin a new search.

1. At **Enter a string to search for patrons by name:**, type **One** and then press Enter.

1. At **Enter your choice:**, type **2** and then press Enter.

1. Verify that the first book loan, **Book One**, is marked **Returned: True**.

1. At **Enter your choice:**, type **q** and then press Enter.

1. Verify that the application exits and the debug session ends. If the debug session is still running, stop it.

    > **TIP**: Running the application updates the sample data in **library/infrastructure/Json/Loans.json**, for example when you return a book. If you run the application again, the results might not match the steps in this exercise. To restore the original sample data, run the following command in the terminal from the **AccelerateDevGHCopilot** folder. If the terminal is in the **library** folder, run `cd ..` first.
    >
    > ```bash
    > git restore library/infrastructure/Json
    > ```

## Create the project documentation for the README file

Readme files provide project contributors and stakeholders with essential information about a code repository. They help users understand the purpose of the project, how to use it, and how to contribute. A well-structured README file can significantly improve the usability and maintainability of a project.

You need a README file that includes the following sections:

- **Project Title**: A brief, clear title for the project.
- **Description**: A detailed explanation of what the project is and what it does.
- **Project Structure**: A breakdown of the project structure, including key folders and files.
- **Key Classes and Interfaces**: A list of key classes and interfaces in the project.
- **Usage**: Instructions on how to use the project, often including code examples.
- **License**: The license that the project is under.

In this section of the exercise, you'll use GitHub Copilot to create project documentation and add it to a **README.md** file.

Use the following steps to complete this section of the exercise:

1. Add a new file named **README.md** to the **AccelerateDevGHCopilot** folder, next to the **library** folder (not inside it).

    GitHub shows a **README.md** file at the top of a folder, so this is where readers expect to find it.

1. Open the Chat view (**Ctrl+Alt+I**, macOS **⌃⌘I**) and check that **Ask** is selected in the agent picker.

1. To generate project documentation for your README file, enter the following prompt:

    ```plaintext
    #codebase Generate the contents of a README.md file for a code repository.
    Use "Library App" as the project title. The README file should include the 
    following sections: Description, Project Structure, Key Classes and Interfaces, 
    Usage, License. Format all sections as raw markdown. Use a bullet list with 
    indents to represent the project structure. Do not include ".gitignore", ".pyc" files,
    or the ".github" and "__pycache__" folders.
    ```

    > **NOTE**: Using multiple prompts, one for each section of the README file would produce more detailed results. A single prompt is used in this exercise to simplify the process.

1. Review the response to ensure each section is formatted as markdown.

    You can update sections individually to provide more detailed information or if they aren't formatted correctly. You can also copy GitHub Copilot's response to the README file and then make corrections directly in the markdown file.

1. Add the suggested documentation to the README.md file. Use one of these options:

    - Select **Agent** in the agent picker, and then enter the following prompt: `Write the README content from your last response to README.md`. Review the change in README.md, and then select **Keep**.
    - If the response shows the README content in a code block, hover over the code block, select **Copy**, and then paste the content into README.md.

1. Format the README.md file as needed.

    If you enabled Copilot completions for Markdown in the previous lab (the `markdown` item of the `github.copilot.enable` setting), Copilot suggests text as you type in README.md. You can also select a section and press **Ctrl+I** (macOS **⌘I**) to ask inline chat to update it.

1. Check your work. README.md should have the six sections listed at the start of this section: the **Library App** title, **Description**, **Project Structure**, **Key Classes and Interfaces**, **Usage**, and **License**.

## Save your work

Commit your README and push it to your copy on GitHub. This keeps your work in your copy on GitHub, and the next lab starts from a clean working tree. In this lab, you commit straight to the `main` branch. In Lab 03, you learn to use a branch and a pull request.

1. Restore the sample data, so you don't commit test data. Running the app changed **Loans.json**.

    In the terminal, from the **AccelerateDevGHCopilot** folder (run `cd ..` first if you're in the **library** folder), run:

    ```bash
    git restore library/infrastructure/Json
    ```

1. Commit your work and push it to GitHub. In the same terminal, from the **AccelerateDevGHCopilot** folder, run:

    ```bash
    git add .
    git commit -m "Lab 02: add README"
    git push
    ```

    Run from this folder, `git add .` stages only the files in this lab.

## Summary

In this exercise, you learned how to use GitHub Copilot to analyze and document a codebase. You used GitHub Copilot to generate explanations for the project structure, key classes, and data access classes. You also used GitHub Copilot to create a README.md file for the project.

## Clean up

Now that you've finished the exercise, take a minute to ensure that you haven't made changes to your GitHub account or GitHub Copilot subscription that you don't want to keep. If you made any changes, revert them now.

**Next:** [Develop code features using GitHub Copilot](LAB_AK_03_develop_code_features_py.md)
