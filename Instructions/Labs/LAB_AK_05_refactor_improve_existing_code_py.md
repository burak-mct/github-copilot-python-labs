# Refactor existing code using GitHub Copilot

This exercise takes about 30 minutes.

GitHub Copilot can be used to evaluate your entire codebase and suggest updates that help you to refactor and improve your code. In this exercise, you use GitHub Copilot to refactor specified sections of a Python application while making improvements to code quality, reliability, performance, and security.

> **IMPORTANT**: You need your own GitHub account with access to GitHub Copilot. Any Copilot plan works: individual plans (including Free and Student) and organization plans. See <a href="https://docs.github.com/en/copilot/get-started/plans" target="_blank">Plans for GitHub Copilot</a>.

## Before you start

- Complete [Configure your lab environment](LAB_AK_00_configure_lab_environment_py.md) and [Enable GitHub Copilot in Visual Studio Code](LAB_AK_00_enable_github_copilot_in_visual_studio_code.md).
- Open the lab folder in a new window: select **File** > **New Window**, then in the new window select **File** > **Open Folder** and open `LabFiles/05-python-refactor-improve-existing-code/AccelerateDevGHCopilot` from your copy. It already contains the finished work from the previous lab, so you don't need your own code from earlier labs.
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

You handed off an initial version of the library application for review. The review team identified opportunities to improve code quality, performance, readability, maintainability, and security.

This exercise includes the following tasks:

1. Set up the library application in Visual Studio Code.
1. Analyze and refactor code using the Chat view in Ask and Agent modes.
1. Refactor code using inline chat and Agent mode.

## Set up the library application in Visual Studio Code

You work in the `LabFiles/05-python-refactor-improve-existing-code/AccelerateDevGHCopilot` folder that you opened from your copy in [Before you start](#before-you-start). You don't need to clone anything.

> **IMPORTANT**: Open the **AccelerateDevGHCopilot** folder as your workspace, not the root of your copy. Your copy contains the project files for several exercises, and many of them use the same file names. When the root of your copy is your workspace, prompts that use **#codebase** can return results from other exercises, and test tools can discover tests from other exercises.

Use the following steps to check the project:

1. In the Visual Studio Code Explorer view, verify the following project structure:

    ```plaintext
    AccelerateDevGHCopilot/library
    ├── application_core
    ├── console
    ├── infrastructure
    └── tests
    ```

1. In the terminal, go to the **library** folder:

    ```plaintext
    cd library
    ```

    Run the terminal commands in the rest of this exercise from the **library** folder.

### Enable pytest

Compared to unittest, pytest has some advantages, such as concise syntax, features like fixtures and parameterization, and better failure reporting. pytest also runs unittest test cases. The starter tests for this exercise import pytest, so they need pytest even when you run them with unittest. You installed pytest in your `.venv` when you configured your lab environment.

Configure pytest as in [Lab 04](LAB_AK_04_develop_unit_tests_pytest.md#configure-pytest-in-the-testing-view). In short:

1. In the Activity Bar, select **Testing** (the beaker icon), and then select **Configure Python Tests**. If you don't see this button, because tests are already configured, open the Command Palette (**Ctrl+Shift+P**, macOS **⇧⌘P**) and run **Python: Configure Tests**.

1. Select **pytest**, and then select the **library** folder, which contains your tests.

1. Select **Run Tests** (the play button at the top of the Testing view).

    The Testing view lists the tests from all three test files, and all tests pass.

1. Run pytest. In the terminal, from the **library** folder, run:

    ```plaintext
    python -m pytest -q
    ```

    **Checkpoint**: The last line of the output is `23 passed` (the time varies), for example:

    ```plaintext
    23 passed in 0.05s
    ```

## Analyze and refactor code using the Chat view in Ask and Agent modes

The `ConsoleApp` class in **console/console_app.py** uses long `if/elif` chains to decide what to do next:

- The `run()` method has a five-branch `if/elif` chain, one branch for each `ConsoleState` value: `PATRON_SEARCH`, `PATRON_SEARCH_RESULTS`, `PATRON_DETAILS`, `LOAN_DETAILS` and `QUIT`.
- The input handlers check the user's choice the same way: `patron_search_results`, `_handle_patron_details_selection`, `_handle_no_loans_selection` and `loan_details`.

Every new state or menu option means another branch. Dictionary dispatch is a common Python alternative: a dictionary maps each state or choice to the function that handles it, and the code looks up the handler instead of testing each case in turn.

The class also uses calls such as `getattr(loan, 'return_date', None)`. These read an attribute safely and return a default value when it's missing. Keep these checks when you refactor.

You need to:

1. Analyze your workspace and investigate how to address your assigned task.
1. Refactor the `ConsoleApp` class (**console/console_app.py**) to replace the `if/elif` chains in `run()` and the input handlers with dictionary dispatch.

### Analyze the code with the Chat view in Ask mode

The Chat view has three built-in agents: **Ask**, **Plan**, and **Agent**. You switch between them in the agent picker. Each one is designed for a different type of interaction with GitHub Copilot.

- **Ask**: Ask GitHub Copilot questions about your codebase. You can ask GitHub Copilot to explain code, suggest changes, or provide information about the codebase.
- **Plan**: Plan code changes before you make them. GitHub Copilot breaks a complex task into smaller steps that you can review before any code changes are made.
- **Agent**: Run GitHub Copilot as an agent. GitHub Copilot can edit files, run commands, and perform other tasks in your workspace.

In this section of the exercise, you use the Chat view in **Ask** mode to analyze your coding assignment.

Use the following steps to complete this section of the exercise:

1. In the Explorer view, expand the **library** folder.

1. Open the GitHub Copilot Chat view.

    The Chat view provides a managed conversational interface for interacting with GitHub Copilot.

    You can toggle the Chat view between open and closed using the **Toggle Chat** button, which is located at the top of the Visual Studio Code window, just to the right of the search textbox.

    ![Screenshot showing the Copilot Toggle Chat button.](./Media/m01-github-copilot-toggle-chat.png)

    You can also use the keyboard shortcut **Ctrl+Alt+I** (macOS **⌃⌘I**) to toggle the Chat view.

1. Select **Ask** in the agent picker, and select **Auto** in the model picker.

    In **Ask** mode, GitHub Copilot answers in the Chat view and doesn't change your files.

    > **NOTE**: You can use a different model if your plan allows it, but responses may differ from those shown in this exercise. The Free plan uses **Auto** only. Free-plan users have a limited number of monthly chat requests, so each prompt counts against your quota.

1. Review and then submit the following prompt:

    ```plaintext
    #codebase Explain how the Python code in this workspace can be improved by refactoring to:
    - replace long `if/elif` chains with dictionary dispatch
    - keep the code explicit and easy to extend
    - handle unknown states and input clearly.
    Then suggest how to refactor this project to apply these improvements.
    ```

1. Take a minute to review the response. A shortened example, with most code suggestions removed:

    > **NOTE**: It's normal to see a very different response, but there should be similar themes.

    > **Code improvement explanation**
    >
    > 1. **Replace long `if/elif` chains with dictionary dispatch.** Long chains are hard to read and grow with every new case. A dictionary that maps each case to a handler function keeps the cases in one place.
    > 1. **Keep the code explicit.** Name the handlers clearly, keep the mapping next to the code that uses it, and avoid magic strings where an enum value exists.
    > 1. **Handle unknown cases clearly.** Use `dict.get()` or `in` to check for a handler, and print a clear message or raise an error when there isn't one.
    >
    > **Example**
    >
    > ```python
    > def handle_action(action, data):
    >     action_map = {
    >         "create": create_item,
    >         "update": update_item,
    >         "delete": delete_item,
    >     }
    >     handler = action_map.get(action)
    >     if handler is None:
    >         raise ValueError(f"Unknown action: {action}")
    >     return handler(data)
    > ```
    >
    > **Suggested refactoring for this project:** In `console/console_app.py`, replace the `if/elif` chain in `ConsoleApp.run()` with a dictionary that maps each `ConsoleState` to its handler method, and replace the chains in the input handlers with dictionaries of actions.

1. Review and then submit the following prompt:

    ```plaintext
    #codebase Which Python files in this workspace use long `if/elif` chains to decide what to do next?
    ```

    The response should name **console/console_app.py**: the `run()` method checks the current `ConsoleState`, and the input handlers (`patron_search_results`, `_handle_patron_details_selection`, `_handle_no_loans_selection` and `loan_details`) check the user's choice.

1. Add the **console/console_app.py** file to the Chat context.

    You can use a drag-and-drop operation to add the files from Visual Studio Code's Explorer view to the Chat view. You can also use the **Add Context** button in the Chat view to add files and other resources.

    > **NOTE**: Adding files to the Chat context ensures that GitHub Copilot considers those files when generating a response. The relevance and accuracy of responses increase when GitHub Copilot understands the context associated with your prompts.

1. Review and then submit the following prompt:

    ```plaintext
    #codebase I need to refactor library/console/console_app.py to: replace the `if/elif` chain in `run()` and the `if/elif` chains in the input handlers with dictionary dispatch; keep the existing `getattr` checks with default values; make the mappings explicit; handle unknown states and input clearly. Provide refactored code to apply.
    ```

    When writing any prompt, clarity and context are important. **#** mentions such as **#codebase** and the files that you attach to the chat give GitHub Copilot the context it needs. **/** commands such as **/explain** are shortcuts for common tasks.

    For a prompt that asks GitHub Copilot how to solve a problem, start with the problem that you're trying to solve. Use concise sentences to describe details, specify constraints, and identify resources. Finally, be sure to tell GitHub Copilot what to include in the response.

    In this case, your prompt begins with your goal. You tell GitHub Copilot that you need to refactor the `library/console/console_app.py` file to:

    - Replace the `if/elif` chains with dictionary dispatch.
    - Keep the existing `getattr` checks with default values.
    - Make the mappings explicit.
    - Handle unknown states and input clearly.

    To finish the prompt, you tell GitHub Copilot what to include in the response: "Provide refactored code to apply."

1. Take a minute to review the response provided by GitHub Copilot. You **don't apply the edits** in this step.

    The response should suggest a dictionary for `run()` and dictionaries of actions for the input handlers. For example, it might refactor `_handle_patron_details_selection` like this:

    ```python
    def _handle_patron_details_selection(self, selection, patron, valid_loans):
        actions = {
            'q': lambda: ConsoleState.QUIT,
            's': lambda: ConsoleState.PATRON_SEARCH,
            'm': lambda: self._renew_membership(patron),
            'b': self.search_books,
        }
        if selection in actions:
            return actions[selection]()
        if selection.isdigit():
            return self._select_loan(int(selection), valid_loans)
        print("Invalid input. Please enter a number, 'm', 'b', 's', or 'q'.")
        return ConsoleState.PATRON_DETAILS
    ```

    The letter choices go through the dictionary. Number choices still need their own check, because any number can be typed. The suggestion moves the membership renewal and the loan selection into small helper methods (`_renew_membership` and `_select_loan`).

1. In the Chat view, hover the mouse pointer over the code sample included in the response.

1. Notice the buttons that appear in the top-right corner of the code snippet.

1. Hover the mouse pointer over each of the buttons to see a tooltip that describes the action.

    You **don't apply the edits** in this step.

> **NOTE**: You could use Ask mode to update the code. However, Agent mode edits your files directly, and you can review each change before you keep it.

### Refactor the ConsoleApp class using the Chat view in Agent mode

The Chat view's Agent mode can edit the code in your workspace directly. You can use the Agent mode to refactor code, add comments, or make other changes to your code.

1. In the Chat view, select **Agent** in the agent picker.

    In Agent mode, GitHub Copilot edits the files in your workspace directly. The code editor shows the suggested changes with **Keep** and **Undo** controls.

    > **IMPORTANT**: When you use the Chat view in agent mode, GitHub Copilot may make multiple premium requests to complete a single task.

1. Add the **console/console_app.py** file to the Chat context.

1. Review and then submit the following prompt:

    ```plaintext
    #codebase Refactor the ConsoleApp class in library/console/console_app.py. Replace the `if/elif` chain in `run()` with a dictionary that maps each ConsoleState to its handler method. Replace the `if/elif` chains that handle the user's choice in `patron_search_results`, `_handle_patron_details_selection`, `_handle_no_loans_selection` and `loan_details` with dictionaries of actions. Keep number selection, the existing messages and the `getattr` checks with default values. Handle unknown states and input clearly. Don't change how the app behaves.
    ```

    The agent should update the `ConsoleApp` class and provide a summary similar to the following:

    ```plaintext
    The ConsoleApp class now uses a dictionary in run() to map each ConsoleState to its handler, and dictionaries of actions in the input handlers. Unknown states raise a clear error, and unknown input prints a message as before.
    ```

1. Take a minute to review the suggested code updates in **console_app.py**. Check that:

    - `run()` uses a dictionary that maps each `ConsoleState` to its handler method, instead of an `if/elif` chain.
    - The input handlers look up the user's choice in a dictionary of actions.
    - Number selections and the "Invalid input" messages still work as before.
    - The `getattr(..., None)` checks are still there.

1. In the Chat view, to keep all updates, select **Keep**.

    You can also use the **Keep** and **Undo** controls in the code editor to keep or undo each change.

1. Take a minute to review the updated `run` method.

    GitHub Copilot should have replaced the `if/elif` chain with a `state_handlers` dictionary that maps each `ConsoleState` to its handler method. The updated method should look similar to the following:

    ```python
    def run(self) -> None:
        state_handlers = {
            ConsoleState.PATRON_SEARCH: self.patron_search,
            ConsoleState.PATRON_SEARCH_RESULTS: self.patron_search_results,
            ConsoleState.PATRON_DETAILS: self.patron_details,
            ConsoleState.LOAN_DETAILS: self.loan_details,
        }
        while self._current_state != ConsoleState.QUIT:
            handler = state_handlers.get(self._current_state)
            if handler is None:
                raise ValueError(f"Unknown console state: {self._current_state}")
            self._current_state = handler()
    ```

    The loop looks up the handler for the current state in the dictionary, raises an error for an unknown state, and stores the state that the handler returns. It stops when the state is `QUIT`.

1. Check that the refactor didn't break anything. In the terminal, from the **library** folder, run the tests:

    ```plaintext
    python -m pytest -q
    ```

    **Checkpoint**: The last line is still `23 passed` (the time varies).

1. Run the app and try a short search. In the terminal, from the **library** folder, run:

    ```plaintext
    python console/main.py
    ```

    Type **One** and press Enter, type **2** and press Enter, and then type **q** and press Enter. You should see output like this (your dates can differ):

    ```plaintext
    Enter a string to search for patrons by name: One

    Matching Patrons:
    1) Patron Forty-One
    2) Patron One
    3) Patron Thirty-One
    4) Patron Twenty-One
    Input Options:
     - "s" for new search
     - "q" to quit
     - type a number to select a list item.
    Enter your choice: 2

    Name: Patron One
    Membership Expiration: 2027-12-01 00:40:43.158972

    Book Loans History:
    1) Book One - Due: 2028-06-24 10:00:00 - Returned: False
    2) Book Twelve - Due: 2026-01-15 10:00:00 - Returned: True
    Input Options:
     - "m" to extend patron's membership
     - "s" for new search
     - "b" to check for book availability
     - "q" to quit
     - type a number to select a list item.
    Enter your choice: q
    ```

    The app exits after **q**. If you see an error instead, ask Copilot to fix it, or select **Undo** and try again.

## Refactor code using inline chat and Agent mode

By adopting Python's **list comprehensions**, **generator expressions**, and **built-in functions** like `any()`, `all()`, `sum()`, `max()`, `next()`, and `sorted()`, the codebase can become more concise, expressive, and efficient, reducing boilerplate and potential errors associated with manual iteration and data processing.

This section of the exercise includes the following tasks:

- Refactor the `JsonPatronRepository` class using inline chat, and then explain the result with a smart action.
- Refactor the `checkout_book` method using inline chat.
- Refactor the `JsonLoanRepository` and `PatronService` classes using Agent mode.
- Test and run the application.

### Refactor the JsonPatronRepository class using inline chat

1. In the Explorer view, expand the **library/infrastructure** folder, and then open the **json_patron_repository.py** file and examine the **`JsonPatronRepository` class**.

1. To select the **`JsonPatronRepository` class**, highlight the entire class.

    ```python
    class JsonPatronRepository(IPatronRepository):
        def __init__(self, json_data: JsonData):
            self._json_data = json_data
    
        def get_patron(self, patron_id: int) -> Optional[Patron]:
            for patron in self._json_data.patrons:
                if patron.id == patron_id:
                    return patron
            return None
    
        def search_patrons(self, search_input: str) -> List[Patron]:
            results = []
            for p in self._json_data.patrons:
                if search_input.lower() in p.name.lower():
                    results.append(p)
            n = len(results)
            for i in range(n):
                for j in range(0, n - i - 1):
                    if results[j].name > results[j + 1].name:
                        results[j], results[j + 1] = results[j + 1], results[j]
            return results
    
        def update_patron(self, patron: Patron) -> None:
            for idx in range(len(self._json_data.patrons)):
                if self._json_data.patrons[idx].id == patron.id:
                    self._json_data.patrons[idx] = patron
                    self._json_data.save_patrons(self._json_data.patrons)
                    return
    
        def add_patron(self, patron: Patron) -> None:
            self._json_data.patrons.append(patron)
            self._json_data.save_patrons(self._json_data.patrons)
            self._json_data.load_data()
    
        def get_all_patrons(self) -> List[Patron]:
            return self._json_data.patrons
    
        def find_patrons_by_name(self, name: str) -> List[Patron]:
            result = []
            for patron in self._json_data.patrons:
                if patron.name.lower() == name.lower():
                    result.append(patron)
            return result
    
        def get_all_books(self):
            return self._json_data.books
    
        def get_all_book_items(self):
            return self._json_data.book_items
    ```

1. Press **Ctrl+I** (macOS **⌘I**) to open inline chat, and then enter the following prompt:

    ```plaintext
    #selection Refactor the manual loops in this class to use comprehensions, `next()` and `sorted()`.
    ```

1. Take a minute to review the suggested update.

    The suggested updates should look similar to the following code:

    ```python
    # --code continues--
    def get_patron(self, patron_id: int) -> Optional[Patron]:
        return next((patron for patron in self._json_data.patrons if patron.id == patron_id), None)

    def search_patrons(self, search_input: str) -> List[Patron]:
        return sorted(
            (p for p in self._json_data.patrons if search_input.lower() in p.name.lower()),
            key=lambda p: p.name,
        )

    def update_patron(self, patron: Patron) -> None:
        idx = next((i for i, p in enumerate(self._json_data.patrons) if p.id == patron.id), None)
        if idx is not None:
            self._json_data.patrons[idx] = patron
            self._json_data.save_patrons(self._json_data.patrons)

    # --code continues--
    def find_patrons_by_name(self, name: str) -> List[Patron]:
        return [patron for patron in self._json_data.patrons if patron.name.lower() == name.lower()]
    # --code continues--
    ```

1. To keep the suggested update, select **Keep**.

### Explain the search_patrons method with a smart action

1. Select the refactored `search_patrons` method in the editor:

    ```python
    def search_patrons(self, search_input: str) -> List[Patron]:
        return sorted(
            (p for p in self._json_data.patrons if search_input.lower() in p.name.lower()),
            key=lambda p: p.name,
        )
    ```

1. Right-click the selected code, and then select **Explain**.

    The **Explain** smart action provides a detailed explanation of the selected code. For example, the explanation might look like this:

    ```plaintext
    The `search_patrons` method finds patrons whose names contain a given search string, regardless of case. It takes one argument, `search_input`, which is the string to search for. A generator expression goes through `self._json_data.patrons` and keeps only the patrons whose `name` contains `search_input`. Both strings are converted to lowercase, so the search isn't case-sensitive.

    The built-in `sorted()` function then sorts the matching patrons alphabetically by name, using a key function that returns each patron's `name`. `sorted()` always returns a new list, so the method returns a sorted list of matching patrons.

    Note that the search matches any part of the name, not just the beginning, so it can return more results than expected.
    ```

1. Check that nothing broke. In the terminal, from the **library** folder, run:

    ```plaintext
    python -m pytest -q
    ```

    **Checkpoint**: `23 passed`.

### Refactor the checkout_book method using inline chat

1. In the Explorer view, expand the **library/application_core/services** folder, and then open the **loan_service.py** file and examine the **`LoanService` class**.

1. To select the **`LoanService` class**, highlight the entire class, and then examine the `checkout_book` method.

    ```python
    class LoanService(ILoanService):
        EXTEND_BY_DAYS = 14
    
        def __init__(self, loan_repository: ILoanRepository):
            self._loan_repository = loan_repository
    
        def return_loan(self, loan_id: int) -> LoanReturnStatus:
            loan = self._loan_repository.get_loan(loan_id)
            if loan is None:
                return LoanReturnStatus.LOAN_NOT_FOUND
            if loan.return_date is not None:
                return LoanReturnStatus.ALREADY_RETURNED
            loan.return_date = datetime.now()
            try:
                self._loan_repository.update_loan(loan)
                return LoanReturnStatus.SUCCESS
            except Exception:
                return LoanReturnStatus.ERROR
    
        def extend_loan(self, loan_id: int) -> LoanExtensionStatus:
            loan = self._loan_repository.get_loan(loan_id)
            if loan is None:
                return LoanExtensionStatus.LOAN_NOT_FOUND
            if loan.patron and loan.patron.membership_end < datetime.now():
                return LoanExtensionStatus.MEMBERSHIP_EXPIRED
            if loan.return_date is not None:
                return LoanExtensionStatus.LOAN_RETURNED
            if loan.due_date < datetime.now():
                return LoanExtensionStatus.LOAN_EXPIRED
            try:
                loan.due_date = loan.due_date + timedelta(days=self.EXTEND_BY_DAYS)
                self._loan_repository.update_loan(loan)
                return LoanExtensionStatus.SUCCESS
            except Exception:
                return LoanExtensionStatus.ERROR
    
        def checkout_book(self, patron, book_item, loan_id=None) -> Loan:
            from ..entities.loan import Loan
            from datetime import datetime, timedelta
            # Generate a new loan ID if not provided
            if loan_id is None:
                all_loans = getattr(self._loan_repository, 'get_all_loans', lambda: [])()
                max_id = 0
                for l in all_loans:
                    if l.id > max_id:
                        max_id = l.id
                loan_id = max_id + 1 if all_loans else 1
            now = datetime.now()
            due = now + timedelta(days=14)
            new_loan = Loan(
                id=loan_id,
                book_item_id=book_item.id,
                patron_id=patron.id,
                patron=patron,
                loan_date=now,
                due_date=due,
                return_date=None,
                book_item=book_item
            )
            self._loan_repository.add_loan(new_loan)
            return new_loan
    ```

1. Press **Ctrl+I** (macOS **⌘I**) to open inline chat, and then enter the following prompt:

    ```plaintext
    #selection Refactor the manual loop in `checkout_book` that finds the highest loan ID to use a generator expression with `max()`.
    ```

1. Take a minute to review the suggested update. The loop that finds the highest loan ID becomes one line:

    ```python
    loan_id = max((l.id for l in all_loans), default=0) + 1
    ```

    `default=0` covers the case where there are no loans yet, so the first loan ID is still `1`.

    The full `checkout_book` method should look similar to the following code:

    ```python
    # --code continues--
    def checkout_book(self, patron, book_item, loan_id=None) -> Loan:
        from ..entities.loan import Loan
        from datetime import datetime, timedelta
        # Generate a new loan ID if not provided
        if loan_id is None:
            all_loans = getattr(self._loan_repository, 'get_all_loans', lambda: [])()
            loan_id = max((l.id for l in all_loans), default=0) + 1
        now = datetime.now()
        due = now + timedelta(days=14)
        new_loan = Loan(
            id=loan_id,
            book_item_id=book_item.id,
            patron_id=patron.id,
            patron=patron,
            loan_date=now,
            due_date=due,
            return_date=None,
            book_item=book_item
        )
        self._loan_repository.add_loan(new_loan)
        return new_loan
    ```

    Refactoring to use generator expressions replaces manual iteration with concise, memory-efficient constructs that *work seamlessly with built-in functions* like `max()`, `any()`, and `sum()`. This reduces boilerplate code and potential errors. Generator expressions also don't create intermediate lists in memory, which helps when you process large datasets. Overall, these changes make the codebase more Pythonic, readable, and maintainable.

1. To keep the suggested update, select **Keep**.

### Refactor the JsonLoanRepository and PatronService classes using Agent mode

Two classes still use manual `for` loops.

The **JsonLoanRepository** class (**library/infrastructure/json_loan_repository.py**) manages library book loans. It includes the following methods that use manual `for` loops:

- `get_loan` and `update_loan` search the loans for a matching ID.
- `get_loans_by_patron_id` finds all loans for a patron.
- `get_overdue_loans` finds loans that are past their due date and haven't been returned.
- `sort_loans_by_due_date` sorts the loans by due date by using a manual bubble sort.

The **PatronService** class (**library/application_core/services/patron_service.py**) has a `find_patron_by_name` method that builds a list of matching patrons in a manual loop.

Use the following steps to complete this section of the exercise:

1. Open the **json_loan_repository.py** file, and take a minute to review some of the methods in the **JsonLoanRepository** class.

    ```python
    #  ----code continues----
    class JsonLoanRepository(ILoanRepository):
        def __init__(self, json_data: JsonData):
            self._json_data = json_data
    
        #  ----code continues----
        def get_loans_by_patron_id(self, patron_id: int):
            result = []
            for loan in self._json_data.loans:
                if loan.patron_id == patron_id:
                    result.append(loan)
            return result
    
        #  ----code continues----
        def get_overdue_loans(self, current_date):
            overdue = []
            for loan in self._json_data.loans:
                if loan.return_date is None and loan.due_date < current_date:
                    overdue.append(loan)
            return overdue
    
        def sort_loans_by_due_date(self):
            # Manual bubble sort for demonstration
            n = len(self._json_data.loans)
            for i in range(n):
                for j in range(0, n - i - 1):
                    if self._json_data.loans[j].due_date > self._json_data.loans[j + 1].due_date:
                        self._json_data.loans[j], self._json_data.loans[j + 1] = self._json_data.loans[j + 1], self._json_data.loans[j]
            return self._json_data.loans
    ```

1. Open the **patron_service.py** file, and review the `find_patron_by_name` method.

    ```python
    def find_patron_by_name(self, name: str):
        results = []
        all_patrons = self._patron_repository.get_all_patrons()
        for patron in all_patrons:
            if patron.name.lower() == name.lower():
                results.append(patron)
        return results
    ```

1. In the Chat view, select **Agent** in the agent picker.

    Agent mode is designed for running GitHub Copilot as an agent. You can use natural language to specify a high-level task. The agent evaluates the task, plans the work needed, and applies the changes to your codebase.

    As it processes your request, the agent monitors the outcome of its edits and tools, and iterates to resolve any issues that arise. If the agent can't resolve an issue, it asks you to intervene. For example, it might ask for more context or ask you to cancel.

    > **IMPORTANT**: When you use the Chat view in agent mode, GitHub Copilot may make multiple premium requests to complete a single task. Premium requests can be used by user-initiated prompts and follow-up actions Copilot takes on your behalf. The total number of premium requests used is based on the complexity of the task, the number of steps involved, and the model selected.

1. Enter the following prompt:

    ```plaintext
    #codebase Refactor the manual `for` loops in the JsonLoanRepository class (library/infrastructure/json_loan_repository.py) and the PatronService class (library/application_core/services/patron_service.py) to use comprehensions, `next()` and `sorted()`. Keep the behavior the same.
    ```

1. Monitor the agent's progress as it refactors the code.

    The agent might work in several passes and review its own edits. If it asks for permission to run a command, such as the tests, check the command before you allow it.

1. Once the agent has finished, take a minute to review the suggested updates.

    In **JsonLoanRepository**, check that:

    - `get_loan` and `update_loan` use `next()` (with `enumerate()` in `update_loan`) instead of manual loops.
    - `get_loans_by_patron_id` and `get_overdue_loans` use list comprehensions.
    - `sort_loans_by_due_date` uses the built-in `sorted()` function instead of the bubble sort.

    The suggested updates should look similar to the following code:

    ```python
    #  ----code continues----
    def get_loan(self, loan_id: int) -> Optional[Loan]:
        return next((loan for loan in self._json_data.loans if loan.id == loan_id), None)

    def update_loan(self, loan: Loan) -> None:
        idx = next((i for i, l in enumerate(self._json_data.loans) if l.id == loan.id), None)
        if idx is not None:
            self._json_data.loans[idx] = loan
            self._json_data.save_loans(self._json_data.loans)

    #  ----code continues----
    def get_loans_by_patron_id(self, patron_id: int):
        return [loan for loan in self._json_data.loans if loan.patron_id == patron_id]

    #  ----code continues----
    def get_overdue_loans(self, current_date):
        return [loan for loan in self._json_data.loans if loan.return_date is None and loan.due_date < current_date]

    def sort_loans_by_due_date(self):
        self._json_data.loans = sorted(self._json_data.loans, key=lambda l: l.due_date)
        return self._json_data.loans
    ```

    In **PatronService**, `find_patron_by_name` should use a list comprehension:

    ```python
    def find_patron_by_name(self, name: str):
        return [
            patron
            for patron in self._patron_repository.get_all_patrons()
            if patron.name.lower() == name.lower()
        ]
    ```

1. To keep all updates, select **Keep**.

1. Run the tests. In the terminal, from the **library** folder, run:

    ```plaintext
    python -m pytest -q
    ```

    **Checkpoint**: `23 passed`.

These updates make the code more concise, readable, and Pythonic while preserving the original behavior.

### Test and run the application

Now that you've refactored the code, it's time to run the application and check that the refactored code works as expected.

1. To run the application in Visual Studio Code using Python, open **library/console/main.py** in the editor, and then press **F5** (or select **Run** > **Start Debugging**). If you're prompted to select a debugger, select **Python Debugger**, and then select **Python File**.

    The application runs in the integrated terminal. You can also run the application without the debugger by running `python console/main.py` from the **library** folder.

    > **TIP**: The following steps assume the original sample data. If you returned a book while running the application earlier, restore the sample data first. In the terminal, go to the **AccelerateDevGHCopilot** folder, run `git restore`, and then go back to the **library** folder:
    >
    > ```plaintext
    > cd ..
    > git restore library/infrastructure/Json
    > cd library
    > ```

    The following steps guide you through a simple use case.

1. When prompted for a patron name, type **One** and then press Enter.

    You should see a list of patrons that match the search query.

    > **NOTE**: The patron search isn't case-sensitive, and it matches any part of the patron's name.

1. At the `Enter your choice:` prompt, type **2** and then press Enter.

    Entering **2** selects the second patron in the list.

    You should see the patron's name and membership status followed by book loan details.

1. At the `Enter your choice:` prompt, type **1** and then press Enter.

    Entering **1** selects the first book in the list.

    You should see book details listed, including the due date and return status.

1. At the `Enter your choice:` prompt, type **r** and then press Enter.

    Entering **r** returns the book.

1. Verify that the message "Book was successfully returned." is displayed.

    The message "Book was successfully returned." should be followed by the book details. Returned books are marked with **Returned: True**.

1. To begin a new search, type **s** and then press Enter.

1. When prompted for a patron name, type **One** and then press Enter.

1. At the `Enter your choice:` prompt, type **2** and then press Enter.

1. Verify that the first book loan is marked **Returned: True**.

1. At the `Enter your choice:` prompt, type **q** and then press Enter.

1. Verify that the application exits and the debug session ends. If the debug session is still running, stop it.

## Save your work

Save your work in your copy on GitHub with a branch and a pull request, as in Lab 03.

1. Restore the sample data. In the terminal, from the **AccelerateDevGHCopilot** folder (run `cd ..` first if you're in the **library** folder), run:

    ```bash
    git restore library/infrastructure/Json
    ```

1. Create a branch, and commit and push your changes. In the same terminal, from the **AccelerateDevGHCopilot** folder, run:

    ```bash
    git switch -c lab05-refactor
    git add .
    git commit -m "Lab 05: refactor the library app"
    git push -u origin lab05-refactor
    ```

1. On GitHub, create a pull request from `lab05-refactor` into `main` and merge it, as in Lab 03.

1. Switch back to `main` and pull the merged changes. In the terminal, from the **AccelerateDevGHCopilot** folder, run:

    ```bash
    git switch main
    git pull
    ```

## Summary

In this exercise, the focus was on refactoring and improving existing code with the help of GitHub Copilot. You replaced long `if/elif` chains with dictionary dispatch, and replaced manual loops with Pythonic constructs such as list comprehensions, generator expressions, and built-in functions. You used GitHub Copilot's Ask mode, inline chat, the **Explain** smart action, and Agent mode to analyze code, generate refactoring suggestions, and apply improvements directly in Visual Studio Code. These approaches improved code quality, readability, maintainability, and performance. With these skills, you can now confidently refactor and modernize Python projects, making your codebase more robust and efficient as you continue to develop new features.

## Clean up

Now that you've finished the exercise, take a minute to ensure that you haven't made changes to your GitHub account or GitHub Copilot subscription that you don't want to keep. If you made any unwanted changes, revert them now.

You've finished the Python labs. Go back to the [README](../../README.md) to review the labs or start again.
