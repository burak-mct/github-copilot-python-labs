# Develop new code features using GitHub Copilot

This exercise takes about 60 minutes.

GitHub Copilot's code completion and interactive chat features help developers write code faster and with fewer errors. It provides suggestions for code snippets, functions, and even entire classes based on the context of the code being written. In this exercise, you use GitHub Copilot to accelerate the development of new code features in Visual Studio Code.

> **IMPORTANT**: You need your own GitHub account with access to GitHub Copilot. Any Copilot plan works: individual plans (including Free and Student) and organization plans. See <a href="https://docs.github.com/en/copilot/get-started/plans" target="_blank">Plans for GitHub Copilot</a>.

## Before you start

- Complete [Configure your lab environment](LAB_AK_00_configure_lab_environment_py.md) and [Enable GitHub Copilot in Visual Studio Code](LAB_AK_00_enable_github_copilot_in_visual_studio_code.md).
- Open the lab folder in a new window: select **File** > **New Window**, then in the new window select **File** > **Open Folder** and open `LabFiles/03-python-develop-code-features/AccelerateDevGHCopilot` from your copy. It already contains the finished work from the previous lab, so you don't need your own code from earlier labs.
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

An initial version of your library application was tested by end users and several additional features are requested. Your team agreed to work on the following features:

- Book availability: Enable a librarian to determine the availability status of a book. This feature should display a message indicating that a book is available for loan or the return due date if the book is currently on loan.

- Book loans: Enable a librarian to loan a book to a patron (if the book is available). This feature should display the option for a patron to receive a book on loan, update Loans.json with the new loan, and display updated loan details for the patron.

- Book reservations: Enable a librarian to reserve a book for a patron (unless the book is already reserved). This feature should implement a new book reservation process. This feature may require creating a new Reservations.json file along with the new classes and interfaces required to support the reservation process.

Each team member will work on one of the new features and then regroup. You'll work on the feature to determine the availability status of a book. Your coworker will work on the feature to loan a book to a patron. The final feature, to reserve a book for a patron, will be developed after the other two features are completed.

This exercise includes the following tasks:

1. Check the Library application in Visual Studio Code.

1. Create a `book-availability` branch in your copy of the repository.

1. Develop a new "book availability" feature.

    - Use GitHub Copilot suggestions to help implement the code more quickly and accurately.
    - Push your code updates to the `book-availability` branch of your repository on GitHub.

1. Merge your "book availability" updates into the `main` branch with a pull request.

## Check the Library application in Visual Studio Code

You work in your own copy of this repository. You don't clone another repository or create a new one.

Use the following steps to check the Library application:

1. Check that Visual Studio Code has the `LabFiles/03-python-develop-code-features/AccelerateDevGHCopilot` folder from your copy open (see [Before you start](#before-you-start)).

1. In the Explorer view, check that you see the following project structure:

    ```plaintext
    AccelerateDevGHCopilot
    ├── library
    │   ├── application_core
    │   ├── console
    │   ├── infrastructure
    │   └── tests
    └── README.md
    ```

1. Check that the tests pass.

    In the terminal, go to the **library** folder and run the tests:

    ```bash
    cd library
    python -m unittest discover tests
    ```

    You should see `Ran 4 tests` and then `OK`.

1. Take a minute to see how the console app works. Two types in the **library/console** folder control it:

    - `CommonActions` (**common_actions.py**) lists the options that a screen can offer, such as "s" for a new search or "q" to quit.
    - `ConsoleState` (**console_state.py**) says which screen the app shows next, such as `PATRON_SEARCH` or `PATRON_DETAILS`.

    Each handler method in `ConsoleApp` (**console_app.py**) returns the next `ConsoleState`, and the `run()` method shows that screen.

## Create a branch for the feature

Before you start developing the new "book availability" feature, you create a new branch. This lets you work on the feature without changing the `main` branch. You merge the feature into `main` when the code is ready.

Use the following steps to complete this section of the exercise:

1. Open the Source Control view (**Ctrl+Shift+G**, macOS **⌃⇧G**).

    Source Control shows your copy's repository. If it doesn't, see [Before you start](#before-you-start).

1. Check that the current branch is **main**. The status bar at the bottom of the window shows the branch name.

1. Select **main** in the status bar, and then select **Create new branch...**.

1. Type `book-availability` (with the hyphen) as the branch name, and then press Enter.

    The status bar now shows **book-availability**.

    > **TIP**: You can also create the branch in the terminal: `git switch -c book-availability`.

You push the branch to GitHub later, after you commit your changes.

## Use GitHub Copilot to develop a new "book availability" feature

In this section of the exercise, you use GitHub Copilot to develop a new feature for the Library application. The requested feature will enable a librarian to check whether a book is available for loan, a common scenario that your current Library application doesn't support.

To implement the book availability feature, you'll need to complete the following updates:

- Add a new `SEARCH_BOOKS` action to the `CommonActions` class in **library/console/common_actions.py**.

- Update the `write_input_options` method in **library/console/console_app.py**.

  - Add support for the new `CommonActions.SEARCH_BOOKS` option.
  - Display the option to check if a book is available for loan.

- Update the `_handle_patron_details_selection` method in **library/console/console_app.py**.

  - Add an `elif` block that handles the `SEARCH_BOOKS` action (the user enters `b`).
  - The `elif` block for the `SEARCH_BOOKS` action should call a new method named `search_books`.

- Update the `patron_details` method in **library/console/console_app.py**.

  - Add `CommonActions.SEARCH_BOOKS` to `options` before calling `_get_patron_details_input`.

- Update the `_handle_no_loans_selection` method in **library/console/console_app.py**.

  - Handle the `SEARCH_BOOKS` action (the user enters `b`) by calling `search_books`, so that patrons without loans can search too.

- Create a new `search_books` method in **library/console/console_app.py**.

  - The `search_books` method should read a user provided book title.
  - Check if a book is available for loan, and display a message stating either:

    - "`{book.title}` is available for loan", or
    - "`{book.title}` is on loan. The return due date is `{loan.due_date}`."

GitHub Copilot Chat can help you implement the code updates needed to complete the new feature.

- You can use inline chat to implement smaller, more discrete code updates based on your requirements.
- You can use the Chat view to work on larger code updates that may require a more conversational and iterative approach.

### Implement "book availability" updates using Copilot inline chat

Inline chat lets you interact with GitHub Copilot directly in your code editor. You can use inline chat to ask questions, request code suggestions, and get explanations for the code generated by GitHub Copilot. To open inline chat, select some code and press **Ctrl+I** (macOS **⌘I**).

Use the following steps to complete this section of the exercise:

1. Open the Explorer view.

1. Expand the **library/console** folder.

1. Open the **console/common_actions.py** file, and then **select** the `CommonActions` class.

    You need to add a new `SEARCH_BOOKS` action to `CommonActions`.

1. To open inline chat, press **Ctrl+I** (macOS **⌘I**).

1. Enter the following prompt:

    ```plaintext
    Update selection to include a new `SEARCH_BOOKS` action.
    ```

    GitHub Copilot should suggest a code update that adds the new `SEARCH_BOOKS` action to the `CommonActions` class.

1. Review the suggested update and then select **Keep**.

    Your updated code should look similar to the following code snippet:

    ```python
    class CommonActions(Flag):
        REPEAT = 0
        SELECT = auto()
        QUIT = auto()
        SEARCH_PATRONS = auto()
        SEARCH_BOOKS = auto() # added
        RENEW_PATRON_MEMBERSHIP = auto()
        RETURN_LOANED_BOOK = auto()
        EXTEND_LOANED_BOOK = auto()
    ```

    Notice the addition of `SEARCH_BOOKS = auto()` to `CommonActions`.

1. Open the **library/console/console_app.py** file.

1. Find and then select the `write_input_options` method in the `ConsoleApp` class.

    You need to add support for the new `CommonActions.SEARCH_BOOKS` option. If the `SEARCH_BOOKS` option is present, display the option to check if a book is available for loan.

1. Press **Ctrl+I** (macOS **⌘I**) to open inline chat, and then enter the following prompt:

    ```plaintext
    Update selection to include an option for the `CommonActions.SEARCH_BOOKS` action. Use the letter "b" and the message "to check for book availability".
    ```

    GitHub Copilot should suggest a code update that adds a new `if` block for the `SEARCH_BOOKS` action.

1. Review the suggested update and then select **Keep**.

    The suggested update should be similar to the following code snippet:

    ```python
    def write_input_options(self, options):
        print("Input Options:")
        if options & CommonActions.RETURN_LOANED_BOOK:
            print(' - "r" to mark as returned')
        if options & CommonActions.EXTEND_LOANED_BOOK:
            print(' - "e" to extend the book loan')
        if options & CommonActions.RENEW_PATRON_MEMBERSHIP:
            print(' - "m" to extend patron\'s membership')
        if options & CommonActions.SEARCH_PATRONS:
            print(' - "s" for new search')
        if options & CommonActions.SEARCH_BOOKS:
            print(' - "b" to check for book availability')
        if options & CommonActions.QUIT:
            print(' - "q" to quit')
        if options & CommonActions.SELECT:
            print(' - type a number to select a list item.')
    ```

1. Scroll down to find and then select the `_handle_patron_details_selection` method in the **library/console/console_app.py** file.

    Once again, you need to add support for the new `CommonActions.SEARCH_BOOKS` option. Include a case that handles the user selecting the `SEARCH_BOOKS` action (when the user enters "b"). The case calls a new `search_books` method. For now, `search_books` is a placeholder. You implement it later in this exercise.

    You don't need a new `ConsoleState`. After the book search, the app goes back to the patron details screen, so `search_books` returns `ConsoleState.PATRON_DETAILS`.

1. Press **Ctrl+I** (macOS **⌘I**) to open inline chat, and then enter the following prompt:

    ```plaintext
    Update selection to add an `elif` block for "b" (the `CommonActions.SEARCH_BOOKS` action) that returns `self.search_books()`. Also add a `search_books` method to the ConsoleApp class that prints "Book search is not implemented yet." and returns `ConsoleState.PATRON_DETAILS`. Don't add a new ConsoleState.
    ```

    GitHub Copilot should suggest an update that adds a new `elif` block that handles the user selecting the `SEARCH_BOOKS` action, and a `search_books` method.

1. Review the suggested update and then select **Keep**.

    The suggested update should be similar to the following code snippet:

    ```python
    def _handle_patron_details_selection(self, selection, patron, valid_loans):
        if selection == 'q':
            return ConsoleState.QUIT
        elif selection == 's':
            return ConsoleState.PATRON_SEARCH
        elif selection == 'm':
            status = self._patron_service.renew_membership(patron.id)
            print(status)
            self.selected_patron_details = self._patron_repository.get_patron(patron.id)
            return ConsoleState.PATRON_DETAILS
        elif selection == 'b':
            return self.search_books()
        elif selection.isdigit():
            idx = int(selection)
            if 1 <= idx <= len(valid_loans):
                self.selected_loan_details = valid_loans[idx - 1][1]
                return ConsoleState.LOAN_DETAILS
            print("Invalid selection. Please enter a number shown in the list above.")
            return ConsoleState.PATRON_DETAILS
        else:
            print("Invalid input. Please enter a number, 'm', 's', 'b', or 'q'.")
            return ConsoleState.PATRON_DETAILS

    def search_books(self) -> ConsoleState:
        print("Book search is not implemented yet.")
        return ConsoleState.PATRON_DETAILS
    ```

    If Copilot doesn't add the `search_books` method, add it yourself, as shown in the sample.

### Send a selection to the Chat view (Ask)

In this section, you send a code selection from the editor to the Chat view and ask for an update.

1. Open the Chat view (**Ctrl+Alt+I**, macOS **⌃⌘I**), and then select **Ask** in the agent picker.

1. There are two things that you need to accomplish:

    - You need to add `CommonActions.SEARCH_BOOKS` to `options` in both branches of `patron_details`, before calling `_get_patron_details_input`.
    - You also need to handle the `"b"` selection in the `_handle_no_loans_selection` method, which `patron_details` calls for patrons without loans. Like the `elif` block that you added in the previous section, it should return `self.search_books()`.

    You can address both requirements with the same prompt.

1. Locate and then **select** the `patron_details` method in the **library/console/console_app.py** file.

1. Right-click the selection, and then select **Add Selection to Chat**.

1. Enter the following prompt:

    ```plaintext
    Update selection to add `CommonActions.SEARCH_BOOKS` to `options` in both branches, before calling `_get_patron_details_input`. Also update the `_handle_no_loans_selection` method to handle the `"b"` selection by returning `self.search_books()`.
    ```

    GitHub Copilot Chat should suggest a code update that adds `CommonActions.SEARCH_BOOKS` to `options` and handles `"b"` in `_handle_no_loans_selection`. Hover over the suggested code, and then select the **Apply in Editor** icon.

    ![Screenshot showing a GitHub Copilot Ask mode - Apply in Editor icon.](./Media/m03-github-copilot-chat-view-response-ask-mode.png)

1. Review the suggested update and then select **Keep**.

    The updated code should be similar to the following code snippet:

    ```python
    def patron_details(self) -> ConsoleState:
        patron = self.selected_patron_details
        print(f"\nName: {patron.name}")
        print(f"Membership Expiration: {patron.membership_end}")
        loans = self._loan_repository.get_loans_by_patron_id(patron.id)
        print("\nBook Loans History:")

        valid_loans = self._print_loans(loans)

        if valid_loans:
            options = (
                CommonActions.RENEW_PATRON_MEMBERSHIP
                | CommonActions.SEARCH_PATRONS
                | CommonActions.QUIT
                | CommonActions.SELECT
                | CommonActions.SEARCH_BOOKS  # Added SEARCH_BOOKS to options
            )
            selection = self._get_patron_details_input(options)
            return self._handle_patron_details_selection(selection, patron, valid_loans)
        else:
            print("No valid loans for this patron.")
            options = (
                CommonActions.SEARCH_PATRONS
                | CommonActions.QUIT
                | CommonActions.SEARCH_BOOKS  # Added SEARCH_BOOKS to options
            )
            selection = self._get_patron_details_input(options)
            return self._handle_no_loans_selection(selection)

    # ...existing code...

    def _handle_no_loans_selection(self, selection):
        if selection == 'q':
            return ConsoleState.QUIT
        elif selection == 's':
            return ConsoleState.PATRON_SEARCH
        elif selection == 'b':
            return self.search_books()  # Handle SEARCH_BOOKS when no loans
        else:
            print("Invalid input.")
            return ConsoleState.PATRON_DETAILS
    ```

    The `_handle_patron_details_selection` and `search_books` methods from the previous section don't change. You implement the `search_books` method in the next section.

### Plan the search_books method in Ask mode

There's one step remaining to implement the "book availability" updates: create the `search_books` method. The `search_books` method will read a user provided book title, check if a book is available for loan, and display a message indicating the book's availability status. You'll use the Chat view to evaluate the requirements and implement the `search_books` method.

GitHub Copilot's Chat view provides a conversational and interactive environment that isn't available when using inline chat. You can use the Chat view to ask questions, request code suggestions, and get explanations for the code generated by GitHub Copilot. You choose how Copilot works in the agent picker, which has three built-in agents:

- **Ask**: Use Ask to gain a better understanding of your codebase, brainstorm ideas, and get help with coding tasks. The code suggestions generated in Ask can be applied directly to your code or copied to the clipboard.
- **Plan**: Use Plan to plan code changes before implementing them. Copilot breaks a complex task into smaller steps that you can review before any code changes are made.
- **Agent**: Use Agent to define a high-level task and start an agentic code editing session to accomplish that task. Copilot plans the work needed and determines the relevant files and context. The agent can make changes to your code, run commands and tests, and iterate on the results.

You'll use **Ask** to plan the `search_books` method, and then **Agent** to implement it.

Use the following steps to complete this section of the exercise:

1. Take a minute to consider the process requirements for the `search_books` method.

    What's the process that the method needs to complete? What's the return type for this method? Does it require parameters?

    The `search_books` method should implement the following process:

    1. Prompt the user for a book title.
    1. Read the user provided book title.
    1. Check if a book is available for loan.
    1. Display a message stating one of the following options:

        - "`{book.title}` is available for loan"
        - "`{book.title}` is on loan. The return due date is `{loan.due_date}`."

    To build the message options, your code will need to access the following JSON files:

    - **Books.json** is needed to find the matching **Title** and **Id**.
    - **BookItems.json** is needed to find the **BookId** for each physical copy of a book (where **BookId** matches the **Id** in **Books.json**).
    - **Loans.json** is needed to find the **ReturnDate** and **DueDate** for the matching **BookItemId** (where **BookItemId** matches the **Id** in **BookItems.json**).

    > **NOTE**: The **BookItemId** in **Loans.json** refers to the **Id** in **BookItems.json**. The **BookId** in **BookItems.json** refers to the **Id** in **Books.json**.

1. Ensure that you have the following `search_books` method in the **console_app.py** file:

    ```python
    def search_books(self) -> ConsoleState:
        print("Book search is not implemented yet.")
        return ConsoleState.PATRON_DETAILS
    ```

    > **NOTE**: Be sure to remove any code comments created by GitHub Copilot. Unnecessary and inaccurate comments can negatively influence GitHub Copilot's suggestions.

1. In the **console_app.py** file, select the `search_books` method.

1. In the Chat view, select **Ask** in the agent picker and **Auto** in the model picker.

    > **NOTE**: You can use a different model if your plan allows it, but responses may differ from those shown in this exercise. Copilot Free uses Auto only. Free-plan users have a limited number of monthly chat requests, so each prompt counts against your quota.

1. In the Chat view, enter the following prompt:

    ```plaintext
    Update selection to obtain a book title. Prompt the user to "Enter a book title to search for". Read the user input and ensure the book title isn't empty.
    ```

1. Review the suggested update.

    The suggested update should be similar to the following code snippet:

    ```python
    def search_books(self) -> ConsoleState:
        while True:
            book_title = input("Enter a book title to search for: ").strip()
            if not book_title:
                print("No input provided. Please enter a book title.")
            else:
                # Placeholder for future book search logic
                print(f"Searching for book titled: {book_title}")
                break
        return ConsoleState.PATRON_DETAILS
    ```

1. Hover over the suggested code, and then select the **Apply in Editor** icon.

    The suggested code should be visible in the code editor, with options to **Keep** or **Undo**.

1. In the code editor, to accept the suggested code, select **Keep**.

1. Select the `search_books` method.

1. Use drag-and-drop operations to add the following files from the Explorer view to the Chat context:

    - library/console/**console_app.py** (current file selected)
    - library/console/**main.py**
    - library/infrastructure/Json/**Books.json**
    - library/infrastructure/Json/**Loans.json**
    - library/infrastructure/Json/**BookItems.json**
    - library/infrastructure/**json_data.py**
    - library/infrastructure/**json_loan_repository.py**

1. Enter the following prompt:

    ```plaintext
    Provide a simple text overview plan of how to update the search_books method and ConsoleApp class to find a matching book title in the Books.json file. Use the user supplied book title to find a matching book. If a book is found, use Loans.json to check if the book is available for loan. If the book has been returned, display a message stating "book.title is available for loan". If the book is on loan, display a message stating "book.title is on loan. The return due date is loan.due_date". Don't provide code yet. List the general change recommendations for each high level item as a numbered list of paragraphs.
    ```

1. Take a minute to review the suggested updates.

    The response should include the following information:

    ```plaintext
    1. Update the ConsoleApp class to access book data:
    Add a reference to the book repository or the loaded books data from JsonData within the ConsoleApp class. This will allow the search_books method to access the list of all books and perform searches based on user input.

    2. Modify the search_books method to search for a book:
    Update the search_books method to use the user-supplied book title to search for a matching book in the loaded books data (from Books.json). The search should be case-insensitive and match the title exactly or partially, depending on requirements.

    3. Check book availability using loan data:
    Once a matching book is found, use the book's ID to find all related book items (copies) and then check the Loans.json data to determine if any copies are currently on loan (i.e., have a loan record with a null ReturnDate). If all copies are returned, the book is available for loan.

    4. Display book availability status to the user:
    If at least one copy of the book is available (not currently on loan), display a message such as "book.title is available for loan." If all copies are on loan, display a message such as "book.title is on loan. The return due date is loan.due_date," using the due date from the active loan.

    5. Handle no match or multiple matches:
    If no book matches the search, display an appropriate message to the user. Optionally, if multiple books match, prompt the user to refine their search or select from a list.

    6. Keep user in the book search loop:
    After displaying the result, allow the user to search for another book or return to the previous menu, maintaining a smooth user experience.
    ```

    > **NOTE**: The response might include code updates. You don't apply them now. You implement the code updates in the next section.

    You can use **Ask** to analyze code updates, and then use **Agent** to implement them.

### Implement the search_books method in Agent mode

1. In the Chat view, select **Agent** in the agent picker.

    In Agent mode, GitHub Copilot edits your files directly. The code editor shows the suggested changes with **Keep** and **Undo** controls.

    > **IMPORTANT**: When you use the Chat view in agent mode, GitHub Copilot may make multiple premium requests to complete a single task.

1. Use drag-and-drop operations to add the following files to the Chat context:

    - library/console/**console_app.py**
    - library/console/**main.py**
    - library/infrastructure/**json_data.py**
    - library/infrastructure/Json/**Books.json**
    - library/infrastructure/Json/**Loans.json**
    - library/infrastructure/Json/**BookItems.json**

1. Select the `search_books` method in **console_app.py**.

1. Enter the following prompt:

    ```plaintext
    Update the ConsoleApp class so it can access the loaded books data from JsonData, and update main.py to instantiate ConsoleApp with the loaded JsonData instance by passing json_data=json_data. In the search_books method, prompt the user for a book title and search for a matching book in Books.json using a case-insensitive, partial or exact match. If a book is found, use its ID to find all related book items (copies) and check Loans.json to determine if any copies are currently on loan (ReturnDate is null). If at least one copy is available, display a message stating the book is available for loan; if all are on loan, display a message with the book title and the due date of the loan. If no book matches, inform the user, and if multiple books match, prompt for refinement or selection. After the result, ask "Search for another book? (y/n)". On "y", search again; on "n", return to the patron details.
    ```

1. Take a minute to review the suggested updates in the console_app.py file.

    You can use **Previous** and **Next** to navigate through the suggested code updates, or you can scroll manually through the file.

    **console_app.py**

    Code updates that add the `json_data` parameter to the `ConsoleApp` constructor can be found near the top of the `ConsoleApp` class.

    ```python
    class ConsoleApp:
        def __init__(
            self,
            loan_service: ILoanService,
            patron_service: IPatronService,
            patron_repository: IPatronRepository,
            loan_repository: ILoanRepository,
            json_data=None  # <-- Add json_data for direct access to books/items
        ):
            self._current_state: ConsoleState = ConsoleState.PATRON_SEARCH
            self.matching_patrons = []
            self.selected_patron_details = None
            self.selected_loan_details = None
            self._patron_repository = patron_repository
            self._loan_repository = loan_repository
            self._loan_service = loan_service
            self._patron_service = patron_service
            self._json_data = json_data   # <-- store json_data
    ```

    The completed `search_books` method uses `json_data` to find a book by title, find its copies (book items), check for an active loan, and display the availability or loan status.

    ```python
    def search_books(self) -> ConsoleState:
        while True:
            book_title = input("Enter a book title to search for: ").strip()
            if not book_title:
                print("No book title provided. Please try again.")
                continue

            # Case-insensitive, partial or exact match
            books = self._json_data.books
            matches = [b for b in books if book_title.lower() in b.title.lower()]

            if not matches:
                print("No matching books found.")
                again = input("Search again? (y/n): ").strip().lower()
                if again == 'y':
                    continue
                else:
                    return ConsoleState.PATRON_DETAILS

            if len(matches) == 1:
                book = matches[0]
            else:
                print("\nMultiple books found:")
                for idx, b in enumerate(matches, 1):
                    print(f"{idx}) {b.title}")
                selection = input("Select a book by number or 'r' to refine search: ").strip().lower()
                if selection == 'r':
                    continue
                if not selection.isdigit() or not (1 <= int(selection) <= len(matches)):
                    print("Invalid selection.")
                    continue
                book = matches[int(selection) - 1]

            # Find all book items (copies) for this book
            book_items = [bi for bi in self._json_data.book_items if bi.book_id == book.id]
            if not book_items:
                print("No copies of this book are in the library.")
                again = input("Search again? (y/n): ").strip().lower()
                if again == 'y':
                    continue
                else:
                    return ConsoleState.PATRON_DETAILS

            # Find all loans for these book items
            loans = self._json_data.loans
            on_loan = []
            available = []
            for item in book_items:
                # Find latest loan for this item (if any)
                item_loans = [l for l in loans if l.book_item_id == item.id]
                if item_loans:
                    # Get the most recent loan (by LoanDate)
                    latest_loan = max(item_loans, key=lambda l: l.loan_date or l.due_date or l.return_date or 0)
                    if latest_loan.return_date is None:
                        on_loan.append(latest_loan)
                    else:
                        available.append(item)
                else:
                    available.append(item)

            if available:
                print(f"Book '{book.title}' is available for loan.")
            else:
                # All copies are on loan, show due dates
                due_dates = [l.due_date for l in on_loan if l.due_date]
                if due_dates:
                    next_due = min(due_dates)
                    print(f"All copies of '{book.title}' are currently on loan. Next due date: {next_due}")
                else:
                    print(f"All copies of '{book.title}' are currently on loan.")

            again = input("Search for another book? (y/n): ").strip().lower()
            if again == 'y':
                continue
            else:
                return ConsoleState.PATRON_DETAILS
    ```

    **main.py**

    Modified instantiation of `ConsoleApp` to pass in `json_data` so the app can access the JSON data files.

    ```python
    # ...existing code...
        app = ConsoleApp(
            loan_service=loan_service,
            patron_service=patron_service,
            patron_repository=patron_repo,
            loan_repository=loan_repo,
            json_data=json_data  # <-- Pass json_data so ConsoleApp can access books/items/loans
        )
    # ...existing code...
    ```

1. In the Chat view, to keep all edits, select **Keep**.

    Always review GitHub Copilot suggestions before you keep them.

    If you're unsure about the suggested updates, you can keep the changes and then ask GitHub Copilot for an explanation. You can undo the edits if you decide against the updates.

    > **NOTE**: If GitHub Copilot suggests formatting the return date using a specific locale or format, use Python's `datetime.strftime()` method to format the date as needed.

1. Ensure that you kept the updates in both the console_app.py and main.py files.

1. Run the tests to check that your code updates didn't break anything.

    In the terminal, from the **library** folder, run:

    ```bash
    python -m unittest discover tests
    ```

    You should see at least 4 tests (for example, `Ran 4 tests`; more if the agent added tests), and then `OK`.

## Merge your "book availability" updates into the main branch of the repository

It's important to test your code before merging it into the main branch of the repository. Testing ensures that your code works as expected and doesn't introduce any new issues. In this exercise, you'll use manual testing to verify that the "book availability" feature works as expected.

In this section of the exercise, you complete the following tasks:

1. Test the "book availability" feature.
1. Commit and push your changes.
1. Create a pull request to merge your changes into the main branch of the repository.

### Test the "book availability" feature

Manual testing can be used to verify that the new feature works as expected. Using a data source that can be verified is important. In this case, you use the **Books.json** and **Loans.json** files to verify that the new feature reports the availability status of a book correctly.

Use the following steps to complete this section of the exercise:

1. To ensure that you start with the original sample data, restore the sample data files. In the terminal, go to the **AccelerateDevGHCopilot** folder and run `git restore`:

    ```bash
    cd ..
    git restore library/infrastructure/Json
    ```

    This command restores the JSON data files to your last commit. Running the application earlier in this exercise, for example to return a book, might have changed the data.

1. To run the application, go back to the **library** folder and start the app:

    ```bash
    cd library
    python console/main.py
    ```

1. At the `Enter a string to search for patrons by name:` prompt, type **One** and then press Enter.

    You should see a list of patrons that match the search query, followed by an `Input Options:` menu and the `Enter your choice:` prompt.

1. Type **2** (to select "Patron One") and then press Enter.

    You should see the patron's name and membership expiration, followed by the **Book Loans History** list. The first loan is `1) Book One - Due: … - Returned: False`. The input options include `"b" to check for book availability`.

1. To select "Book One", enter **1**.

    The loan details show **Returned: False**.

1. To return the book, enter **r**.

    You should see `Book was successfully returned.`, and the loan details now show **Returned: True**.

1. Return to the patron details for "Patron One":

    - To start a new search, enter **s**.
    - When prompted for a patron name, type **One**, and then enter **2** to select "Patron One".

    Notice that the **Book Loans History** list shows "Book One" as **Returned: True**.

    > **IMPORTANT**: The **b** option is available on the patron details screen, which lists the patron's book loans. It isn't available after you select a specific book loan. If you enter **b** on the book loan details screen, the application displays "Invalid input."

1. Check for book availability:

    - To check for book availability, enter **b**.
    - At the `Enter a book title to search for:` prompt, enter **One**.

    The application should report that "Book One" is available for loan, for example `Book 'Book One' is available for loan.` The exact message depends on the code Copilot wrote. Notice that there's no option to check out "Book One".

1. When you're asked `Search for another book? (y/n)`, enter **n**.

    If your app asks differently, answer its prompt to get back to the patron details.

1. To quit the application, enter **q**.

**There is a problem with the application**. Book availability is being reported, but there's no option to check out a book.

### Fix the checkout book bug in Agent mode

Copilot is an AI tool, and like people, it can make mistakes, so you need to check the results. To fix this bug, you use Agent mode.

1. In the Chat view, select **Agent** in the agent picker.

1. Add the output of your manual test to the chat context.

    In the chat input, type `#terminalLastCommand` and select it. It adds the last command you ran in the terminal, and its output, to the chat context.

    If `#terminalLastCommand` isn't offered, copy the application's output from the terminal and paste it into your prompt in the next steps.

1. Add the code that the agent needs:

    - In the chat input, type `#codebase` and select it. The agent can then search the whole project.
    - Drag **library/console/console_app.py** and **library/application_core/services/loan_service.py** from the Explorer view into the Chat view.

1. Enter the following prompt to address the bug:

    ```plaintext
    My goal is to make it possible for a patron to check out an available book directly from the console app menu. Right now, when I search for a book and it is available, the app only tells me "...is available for loan" but doesn't let me check it out. Please update the search_books method so that when a book is available, the app asks "Would you like to check out this book? (y/n)". On "y", check out the first available copy to the current patron by calling the existing LoanService.checkout_book method, print "Book '<title>' checked out successfully. Due date: <due date>", and return to the patron details. checkout_book already creates and saves the loan and returns it, so don't add a new loan method. Only use enum values and menu option names that are already defined in the codebase. Do not invent, rename, or add new enum values or menu options.
    ```

    Notice that the agent reads specific lines of several files. It makes updates, then checks them, and makes further updates if needed.

1. Review the agent's updates to **console_app.py** near the bottom of the `search_books` method. They should be similar to the following code:

    ```python
    def search_books(self) -> ConsoleState:
        # ...existing code...

            if available:
                print(f"Book '{book.title}' is available for loan.")
                # Prompt for checkout
                checkout = input("Would you like to check out this book? (y/n): ").strip().lower()
                if checkout == 'y':
                    if not self.selected_patron_details:
                        print("No patron selected. Please select a patron first.")
                        return ConsoleState.PATRON_SEARCH
                    # Use the first available copy
                    book_item = available[0]
                    loan = self._loan_service.checkout_book(self.selected_patron_details, book_item)
                    print(f"Book '{book.title}' checked out successfully. Due date: {loan.due_date}")
                    return ConsoleState.PATRON_DETAILS
            else:
        # ...existing code...
    ```

    The `search_books` method now asks whether to check out an available book. If you answer yes, it calls `LoanService.checkout_book` with the current patron and the first available copy. The `checkout_book` method already exists in **loan_service.py**: it creates a new `Loan` that's due in 14 days, saves it to **Loans.json**, and returns it. So the agent shouldn't need to change **loan_service.py**.

1. In the Chat view, to keep all edits, select **Keep**.

1. Test the fix and **complete a book checkout**:

    - From the **library** folder, run `python console/main.py`.
    - Type **One**, and then enter **2** to select "Patron One". "Book One" is still returned from your earlier test.
    - Enter **b**, and then enter **One** as the book title.
    - When you're asked `Would you like to check out this book? (y/n)`, enter **y**. If your app asks differently, answer its prompt to check out the book and get back to the patron details.

    Check that the book is checked out: the **Book Loans History** list for "Patron One" now ends with a new "Book One" loan that shows **Returned: False**. The app also shows a message such as `Book 'Book One' checked out successfully. Due date: …`.

    To quit the application, enter **q**. If issues remain, continue troubleshooting with Agent or Ask as needed.

### Commit and push your changes

1. Restore the sample data so you don't commit test data. Your manual tests changed **Loans.json**.

    In the terminal, from the **AccelerateDevGHCopilot** folder (run `cd ..` first if you're in the **library** folder), run:

    ```bash
    git restore library/infrastructure/Json
    ```

1. Stage only the changes in this lab's folder. In the same terminal, from the **AccelerateDevGHCopilot** folder, run:

    ```bash
    git add .
    ```

    Run from this folder, `git add .` stages only the files in this lab. Changes you made in other labs aren't staged, so they don't end up in this commit.

1. Select the Source Control view.

1. Ensure that the files you updated are listed under **Staged Changes**.

    You should see the common_actions.py, console_app.py, and main.py files listed under **Staged Changes**. No files from the **Json** folder should be listed. If the agent changed other files in this lab, they're listed too. Files from other labs might be listed under **Changes**. Leave them there.

1. Use GitHub Copilot to generate a message for the **Commit**.

    ![Screenshot showing the Generate Commit Message with Copilot button.](./Media/m03-github-copilot-commit-message-python.png)

1. To commit your staged changes, select **Commit**.

1. To push the `book-availability` branch to your repository on GitHub, select **Publish Branch**.

### Create a pull request to merge your changes into the main branch

You've implemented the feature that enables a librarian to determine the availability status of a book. Now you need to merge your changes into the `main` branch of your copy. You create a pull request to do this.

Use the following steps to complete this section of the exercise:

1. In a web browser, open your copy of the repository on GitHub.

1. Start a pull request:

    - If GitHub shows a banner saying that `book-availability` had recent pushes, select the **Compare & pull request** button in the banner.
    - If you don't see the banner, select the **Pull requests** tab, select **New pull request**, set **base** to `main` and **compare** to `book-availability`, and then select **Create pull request**.

1. Ensure that **base** specifies **main**, **compare** specifies **book-availability**, and GitHub shows **Able to merge**.

1. Under **Add a description**, select the Copilot Actions button (the GitHub Copilot icon), and then select the option to generate a summary.

    > **NOTE**: The GitHub Copilot Free plan doesn't support the pull request summary feature at this time.

    If you're using the GitHub Copilot Free plan, you can write your own summary, or use the summary below to complete the pull request.

    ```plaintext
    This pull request adds a book availability feature to the library console app. A librarian can now search for a book by title, see whether it's available for loan, and check out an available copy to the current patron.

    New feature: book search

    - Added a SEARCH_BOOKS action to CommonActions (library/console/common_actions.py).
    - Updated write_input_options to show the "b" option, and patron_details to add SEARCH_BOOKS to the input options (library/console/console_app.py).
    - Added an elif block for "b" in _handle_patron_details_selection and _handle_no_loans_selection that calls the new search_books method.
    - Added search_books, which finds a book by title, checks its copies against the loans, and reports whether it's available or when it's due back. If a copy is available, it offers to check it out with LoanService.checkout_book.

    Data access

    - ConsoleApp now takes a json_data parameter, and main.py passes the loaded JsonData instance to ConsoleApp (library/console/console_app.py, library/console/main.py).
    ```

1. Once the summary is generated, select **Preview**.

1. Take a minute to review the summary.

    The pull request summary generated by GitHub Copilot should be similar to the following example:

    ![Screenshot showing a pull request summary generated using a GitHub Copilot Enterprise account.](./Media/m03-github-copilot-pull-request-summary.png)

1. Select **Create pull request**.

1. If all checks pass and there are no conflicts with the base branch, select **Merge pull request**, and then select **Confirm merge**.

    Notice that you can delete the **book-availability** branch after merging the changes. To delete the branch, select **Delete branch**.

1. Switch back to the Visual Studio Code window.

1. Check that you have no uncommitted changes. In the terminal, from the **AccelerateDevGHCopilot** folder (run `cd ..` first if you're in the **library** folder), run:

    ```bash
    git status
    ```

    Your work is already committed and merged, so the list should be empty. If it lists changes to the sample data, for example because you ran the app again after your commit, discard them with `git restore library/infrastructure/Json`. Don't commit anything on the **book-availability** branch now: it's already merged, so a new commit there wouldn't reach **main**.

1. Switch to the **main** branch: select **book-availability** in the status bar, and then select **main**.

1. Pull the changes from GitHub: run `git pull` in the terminal, or select **Pull** in the **...** menu of the Source Control view.

    > **NOTE**: If the pull fails with `cannot pull with rebase: You have unstaged changes` or `Your local changes to the following files would be overwritten`, you still have uncommitted changes. Put them aside, pull, and then bring them back. In the terminal, from the **AccelerateDevGHCopilot** folder, run:
    >
    > ```bash
    > git stash
    > git pull
    > git stash pop
    > ```

1. Verify that the book-availability feature is available in the **main** branch.

## Summary

In this exercise, you learned how to use GitHub Copilot to develop a new code feature for a Python application. You developed the feature in a new branch using GitHub Copilot's inline chat and Chat view, tested your code, and then merged your changes into the main branch of your repository with a pull request. You also used GitHub Copilot to generate a commit message and a pull request summary.

## Clean up

Now that you've finished the exercise, take a minute to ensure that you haven't made changes to your GitHub account or GitHub Copilot subscription that you don't want to keep. If you made any changes, revert them now.

**Next:** [Develop unit tests using GitHub Copilot](LAB_AK_04_develop_unit_tests_pytest.md)
