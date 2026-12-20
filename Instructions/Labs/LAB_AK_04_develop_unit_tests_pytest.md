# Develop unit tests using GitHub Copilot

This exercise takes about 25 minutes.

The large language models behind GitHub Copilot are trained on a variety of code testing frameworks and scenarios. GitHub Copilot is a great tool for generating test cases, test methods, test assertions and mocks, and test data. In this exercise, you use GitHub Copilot to accelerate the development of unit tests for a Python application.

> **IMPORTANT**: You need your own GitHub account with access to GitHub Copilot. Any Copilot plan works: individual plans (including Free and Student) and organization plans. See <a href="https://docs.github.com/en/copilot/get-started/plans" target="_blank">Plans for GitHub Copilot</a>.

## Before you start

- Complete [Configure your lab environment](LAB_AK_00_configure_lab_environment_py.md) and [Enable GitHub Copilot in Visual Studio Code](LAB_AK_00_enable_github_copilot_in_visual_studio_code.md).
- Open the lab folder in a new window: select **File** > **New Window**, then in the new window select **File** > **Open Folder** and open `LabFiles/04-python-develop-unit-tests-pytest/AccelerateDevGHCopilot` from your copy. It already contains the finished work from the previous lab, so you don't need your own code from earlier labs.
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

You have an initial version of the library application that includes a `tests` folder with unit tests. You need to accelerate the development of additional unit tests using GitHub Copilot.

This exercise includes the following tasks:

1. Set up the library application in Visual Studio Code.

1. Examine the approach to unit testing in the `tests` folder.

1. Extend the tests to begin testing the data access classes in the `library/infrastructure` folder.

## Set up the library application in Visual Studio Code

The library application is in the `AccelerateDevGHCopilot` folder that you opened in **Before you start**.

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

    The last lines should be `Ran 4 tests` and `OK`. Keep the terminal in the **library** folder for the rest of this exercise.

## Examine the approach to unit testing in the tests folder

In this section of the exercise, you use GitHub Copilot to examine the unit testing approach used in the `tests` folder.

Use the following steps to complete this section of the exercise:

1. Expand the **library/tests** folder in the Explorer view.

    The `tests` folder has two unittest files that test the two service classes in `application_core/services`:

    - `test_loan_service.py` tests `loan_service.py`.
    - `test_patron_service.py` tests `patron_service.py`.

1. Open the Chat view (**Ctrl+Alt+I**, macOS **⌃⌘I**).

1. In the agent picker, select **Ask**. In the model picker, select **Auto**.

    > **NOTE**: You can use a different model if your plan allows it, but responses may differ from those shown in this exercise. Free-plan users have a limited number of monthly chat requests, so each prompt counts against your quota.

1. Add the following files to the Chat context. You can drag them from the Explorer view into the Chat view.

    - `library/application_core/services/loan_service.py`
    - `library/application_core/services/patron_service.py`
    - `library/tests/test_loan_service.py`
    - `library/tests/test_patron_service.py`

1. To learn about the existing unit tests, enter the following prompt:

    ```plaintext
    #codebase Explain the approach to unit testing that's been implemented in this workspace.
    ```

    This prompt asks GitHub Copilot to explain the approach to unit testing in the context of the workspace. Adding relevant files to the Chat context improves the response.

1. Take a minute to review GitHub Copilot's response.

    > You should see a description that's similar to the following example:
    >
    > This workspace uses a standard Python unit testing approach with the `unittest` framework and mocking via `unittest.mock.MagicMock`. The main features are:
    >
    > - **Test Classes**: Each service (e.g., `LoanService`, `PatronService`) has a corresponding test class (e.g., `TestLoanService`, `PatronServiceTest`).
    > - **Setup**: The `setUp` method creates a mock repository and injects it into the service under test, isolating business logic from data access.
    > - **Test Methods**: Each method tests a specific behavior, such as successful membership renewal or handling missing data.
    > - **Assertions**: Tests use assertions like `self.assertEqual` to verify expected outcomes.
    > - **Test Data**: Test objects (e.g., `Patron`, `Loan`) are created with relevant attributes for each scenario.
    > - **Test Discovery**: Each test file includes:
    >
    >     ```python
    >     if __name__ == "__main__":
    >         unittest.main()
    >     ```
    >
    > - **Mocking**: Repository methods are mocked to control return values and isolate logic.
    >
    > See examples in `library/tests/test_patron_service.py` and `library/tests/test_loan_service.py`.

1. To analyze the benefits of the current approach, enter the following prompt:

    ```plaintext
    #codebase What are the benefits of this approach to unit testing?
    ```

1. Take a minute to review GitHub Copilot's response.

    You can continue the conversation and ask for more details about specific aspects of the unit testing approach. For example, you can ask about the benefits of using test factories, mocking dependencies, or the overall structure of the tests.

1. Take a minute to consider how you would extend the existing approach to test the `library/infrastructure` folder.

    The `library/infrastructure` folder contains data access classes that interact with the file system to load and save data.

1. Add the following files to the Chat context:

    - `library/application_core/services/loan_service.py`
    - `library/application_core/services/patron_service.py`
    - `library/application_core/enums/loan_extension_status.py`
    - `library/application_core/enums/loan_return_status.py`
    - `library/application_core/enums/membership_renewal_status.py`
    - `library/tests/test_patron_service.py`
    - `library/tests/test_loan_service.py`

1. To ask GitHub Copilot for help extending the tests, enter the following prompt:

    ```plaintext
    #codebase How can I extend the `tests` folder to begin testing methods in the `library/infrastructure` folder?
    Provide a process overview.
    ```

    This prompt asks GitHub Copilot to provide a process overview for extending the tests to cover methods in the `library/infrastructure` folder. Several files are included in the prompt to provide context for the response.

1. Take a minute to review the response from GitHub Copilot.

    >You should see an explanation that's similar to the following example:
    >
    >To extend the `tests` project to cover methods in the `library/infrastructure` project, follow this process:
    >
    >1. **Identify Target Methods**  
    >   Review the code in `infrastructure/` (e.g., `json_data.py`, `json_loan_repository.py`, `json_patron_repository.py`) and select the methods you want to test.
    >
    >2. **Create New Test Files**  
    >   In the `tests/` directory, create new test files such as `test_json_data.py`, `test_json_loan_repository.py`, etc., following the naming convention used for existing tests.
    >
    >3. **Import Classes/Functions**  
    >   In each new test file, import the relevant classes or functions from the `infrastructure` module.
    >
    >4. **Write Test Classes and Methods**  
    >   - Use `unittest.TestCase` as the base class.
    >   - Implement `setUp` if you need to initialize objects or test data.
    >   - Write test methods for each behavior or edge case you want to verify.
    >
    >5. **Mock External Dependencies**  
    >   If the infrastructure code interacts with files or external systems, use `unittest.mock` to mock those dependencies, ensuring tests are isolated and repeatable.
    >
    >6. **Use Assertions**  
    >   Use assertions (`self.assertEqual`, `self.assertTrue`, etc.) to check that the methods behave as expected.
    >
    >7. **Run and Refine Tests**  
    >   Run your tests using the command line or your IDE’s test runner. Refine your tests and code as needed based on the results.
    >
    >**Example Skeleton:**
    >
    >```python
    >import unittest
    >from infrastructure.json_data import JsonData  # Adjust import as needed
    >
    >class TestJsonData(unittest.TestCase):
    >    def test_some_method(self):
    >        # Arrange
    >        # Act
    >        # Assert
    >        pass
    >
    >if __name__ == "__main__":
    >    unittest.main()
    >```
    >
    >**Summary:**  
    >
    >- Add new test files in `tests/` for each infrastructure module.
    >- Import and test methods using `unittest`.
    >- Mock external dependencies as needed.
    >- Use assertions to verify behavior.

    Your results will likely differ slightly. Examine them closely.

> **TIP**: Use GitHub Copilot's **Ask** agent to investigate your approach to testing. Use the responses to plan, develop, or extend your unit tests.

## Extend the tests to begin testing data access classes

The **library/infrastructure** folder contains data access classes that interact with the file system to load and save data. It includes the following classes:

- `JsonData` (`json_data.py`): A class that loads and saves JSON data.
- `JsonLoanRepository` (`json_loan_repository.py`): A class that implements the `ILoanRepository` interface and uses the `JsonData` class to load and save loan data.
- `JsonPatronRepository` (`json_patron_repository.py`): A class that implements the `IPatronRepository` interface and uses the `JsonData` class to load and save patron data.

### Use Agent mode to create a new test class

You can use the **Agent** agent in the Chat view when you have a specific task in mind and want to enable Copilot to autonomously edit your code. For example, you can use it to create and edit files, or to invoke tools to accomplish tasks. In Agent mode, GitHub Copilot can autonomously plan the work needed and determine the relevant files and context. It then makes edits to your codebase and invokes tools to accomplish the request you made.

In this section of the exercise, you use GitHub Copilot's Agent mode to create a new test class for the `get_loan` method of the `JsonLoanRepository` class.

Use the following steps to complete this section of the exercise:

1. In the Chat view, in the agent picker, select **Agent**.

    > **IMPORTANT**: When you use the Chat view in agent mode, GitHub Copilot may make multiple premium requests to complete a single task. Premium requests can be used by user-initiated prompts and follow-up actions Copilot takes on your behalf. The total number of premium requests used is based on the complexity of the task, the number of steps involved, and the model selected.

1. To start an automated task that creates a test class for the `JsonLoanRepository.get_loan` method (`infrastructure/json_loan_repository.py`), enter the following prompt:

    ```plaintext
    Add a `test_json_loan_repository.py` file to the `library/tests` folder. Create a class named `TestJsonLoanRepository`.
    In the `TestJsonLoanRepository` class create a stub method named `get_loan`. Add a reference to classes tested.
    ```

    This prompt asks GitHub Copilot to create a new test file in the `tests` folder. It also asks Copilot to import the classes under test from the `infrastructure` folder.

1. Take a minute to review the response from GitHub Copilot.

    Notice the following updates in the Chat view and code editor:

    - The agent displays status messages as it completes the requested tasks. The first task is to create the **test_json_loan_repository.py** file. If the agent asks to run a command, read it and select **Allow**.

        ![Screenshot showing the Chat view in Agent mode.](./Media/m04-github-copilot-agent-mode-terminal-command-mkdir-py.png)

    - The **test_json_loan_repository.py** file is open in the code editor with edits similar to the following update:

        ```python
        import unittest
        from infrastructure.json_loan_repository import JsonLoanRepository
        from infrastructure.json_data import JsonData
        from application_core.entities.loan import Loan

        class TestJsonLoanRepository(unittest.TestCase):
            def get_loan(self):
                # Stub for get_loan test
                pass

        if __name__ == "__main__":
            unittest.main()
        ```

    The `get_loan` stub isn't collected as a test yet, because its name doesn't start with `test_`. You turn it into a real test later in this exercise.

1. In the Chat view, to accept all changes, select **Keep**.

1. In the Explorer view, expand the **library/tests** folder.

    You should see the following files:

    ```plaintext
    tests
    ├── __init__.py
    ├── test_json_loan_repository.py
    ├── test_loan_service.py
    └── test_patron_service.py
    ```

### Prepare to create unit tests for the get_loan method

In this section of the exercise, you review the `get_loan` method in the `JsonLoanRepository` class (**json_loan_repository.py**) before you create unit tests for it.

Use the following steps to complete this section of the exercise:

1. Check that **Agent** is selected in the agent picker.

    With the **Agent** agent, GitHub Copilot edits the files in your workspace directly. The code editor shows the suggested changes with **Keep** and **Undo** controls.

1. Open the **json_loan_repository.py** file from the **library/infrastructure** folder.

1. Take a minute to review the **json_loan_repository.py** file.

    ```python
    import json
    from datetime import datetime
    from application_core.interfaces.iloan_repository import ILoanRepository
    from application_core.entities.loan import Loan
    from .json_data import JsonData
    from typing import Optional
    
    class JsonLoanRepository(ILoanRepository):
        def __init__(self, json_data: JsonData):
            self._json_data = json_data
    
        def get_loan(self, loan_id: int) -> Optional[Loan]:
            for loan in self._json_data.loans:
                if loan.id == loan_id:
                    return loan
            return None
    
        def update_loan(self, loan: Loan) -> None:
            for idx in range(len(self._json_data.loans)):
                if self._json_data.loans[idx].id == loan.id:
                    self._json_data.loans[idx] = loan
                    self._json_data.save_loans(self._json_data.loans)
                    return
    
        def add_loan(self, loan: Loan) -> None:
            self._json_data.loans.append(loan)
            self._json_data.save_loans(self._json_data.loans)
            self._json_data.load_data()
    
        def get_loans_by_patron_id(self, patron_id: int):
            result = []
            for loan in self._json_data.loans:
                if loan.patron_id == patron_id:
                    result.append(loan)
            return result
    
        def get_all_loans(self):
            return self._json_data.loans
    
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

1. Notice the following methods in **`JsonLoanRepository`**:

    - `__init__(self, json_data: JsonData)`: Initializes repository with a `JsonData` object.
    - `get_loan(self, loan_id: int) -> Optional[Loan]`: Retrieves a loan by its ID.
    - `update_loan(self, loan: Loan) -> None`: Updates an existing loan and saves changes.
    - `add_loan(self, loan: Loan) -> None`: Adds a new loan, saves, and reloads data.
    - `get_loans_by_patron_id(self, patron_id: int)`: Gets all loans for a specific patron.
    - `get_all_loans(self)`: Returns all loans.
    - `get_overdue_loans(self, current_date)`: Returns loans overdue as of `current_date`.
    - `sort_loans_by_due_date(self)`: Sorts loans by due date using bubble sort.

    `get_loans_by_patron_id` and `get_overdue_loans` return lists of loans. `sort_loans_by_due_date` sorts in place and returns the sorted list.

1. Notice how the class uses a `JsonData` object to load and save data:

    - It uses a `JsonData` object (`self._json_data`) to access and modify the in-memory list of loans.
    - It saves changes by calling `self._json_data.save_loans(self._json_data.loans)`.
    - After adding a loan, it calls `self._json_data.load_data()` to refresh in-memory data from storage.

1. Take a minute to consider the field and constructor that `JsonLoanRepository` needs.

    - **Field**: `self._json_data` is an instance of `JsonData`. It holds the in-memory list of loans and provides methods to load and save loan data to the JSON files.
    - **Constructor**: `__init__(self, json_data: JsonData)` requires a `JsonData` object. It assigns the object to `self._json_data`, which all repository methods use to access and save loan data.
    - **How methods use the field**: All methods read the loans through `self._json_data.loans`. Methods that change data (`update_loan`, `add_loan`) call `self._json_data.save_loans()`. `add_loan` also calls `self._json_data.load_data()` to refresh the in-memory data after saving.

The `get_loan` method receives a `loan_id` parameter. It searches `self._json_data.loans` for a loan with a matching ID. If it finds one, it returns the `Loan` object. If it doesn't, it returns `None`.

For unit testing `get_loan`:

- You don't want the tests to read or change the real JSON files. Instead, give `JsonLoanRepository` a small test object that stands in for `JsonData`. It needs a `loans` list, a `save_loans()` method and a `load_data()` method.
- Put one known loan in the `loans` list. Then test two cases: a loan ID that's in the list (the loan is found), and a loan ID that isn't (for example, `999`, so `get_loan` returns `None`).

### Use Agent mode to create unit tests

1. Add the following files to the Chat context:

    - `library/application_core/entities/loan.py`
    - `library/application_core/services/loan_service.py`
    - `library/infrastructure/json_data.py`
    - `library/infrastructure/json_loan_repository.py`
    - `library/tests/test_json_loan_repository.py`

1. Enter the following prompt:

    ```plaintext
    #codebase Create fields and a class constructor for the `test_json_loan_repository.py` file to support unit tests for the get_loan method in the JsonLoanRepository class. Add private fields: _mock_loan_repository, _json_loan_repository, and _json_data. Initialize these fields in the class constructor or in a setUp (for unittest) or setup_method (for pytest). Use a setup method or fixture to populate _json_data with test data for instantiating JsonLoanRepository.
    ```

    This prompt asks GitHub Copilot to suggest fields and a class constructor.

1. Take a minute to review the response from GitHub Copilot.

    You may see a code suggestion that's similar to the following code snippet:

    ```python
    import unittest
    from unittest.mock import MagicMock
    from infrastructure.json_loan_repository import JsonLoanRepository
    from infrastructure.json_data import JsonData
    from application_core.entities.loan import Loan
    from application_core.entities.book_item import BookItem
    from application_core.entities.patron import Patron
    from datetime import datetime, timedelta
    
    class TestJsonLoanRepository(unittest.TestCase):
        def setUp(self):
            # Create a mock JsonData with minimal test data
            self._json_data = MagicMock(spec=JsonData)
            # Create a test loan and supporting objects
            test_patron = Patron(id=1, name="Test Patron", membership_end=datetime.now()+timedelta(days=30), membership_start=datetime.now()-timedelta(days=365))
            test_book_item = BookItem(id=1, book_id=1, acquisition_date=datetime.now()-timedelta(days=100))
            test_loan = Loan(id=1, book_item_id=1, patron_id=1, patron=test_patron, loan_date=datetime.now()-timedelta(days=10), due_date=datetime.now()+timedelta(days=4), return_date=None, book_item=test_book_item)
            self._json_data.loans = [test_loan]
            self._json_loan_repository = JsonLoanRepository(self._json_data)
            self._mock_loan_repository = MagicMock()
    
        def get_loan(self):
            # Stub for get_loan test
            pass
    
    if __name__ == "__main__":
        unittest.main()
    ```

1. In the Chat view, to accept all updates, select **Keep**.

1. Select the contents of the **test_json_loan_repository.py** file, and then enter the following prompt in the Chat view:

    ```plaintext
    #codebase Update the `test_json_loan_repository.py` test file and address the following:
    - Replace the MagicMock with a small `DummyJsonData` class that has `loans`, `save_loans()` and `load_data()`.
    - Use import paths that match this project's folder structure, relative to the `library` folder.
    - Ensure the Loan class is imported correctly.
    - Confirm datetime and timedelta are imported if used.
    - Rename the `get_loan` stub to `test_get_loan`, and test that it finds a loan ID that's in the test data.
    - Add a `test_get_loan_not_found` test for a loan ID that isn't in the test data.
    - Remove any unused variables.
    - Remove any unnecessary or incorrect imports.
    - Use unittest standards.
    ```

    This prompt asks GitHub Copilot to replace the mock with a `DummyJsonData` class that provides sample loans, and to turn the stub into two unit tests for `JsonLoanRepository.get_loan`. The first test calls `get_loan` with a loan ID that's in `DummyJsonData.loans` and checks that the returned loan has that ID. The second test calls `get_loan` with an ID that isn't in the list and checks that it returns `None`.

1. Take a minute to review the `test_json_loan_repository.py` updates suggested by GitHub Copilot.

    You should see a code suggestion that's similar to the following code snippet:

    ```python
    import sys
    import unittest
    from pathlib import Path
    sys.path.append(str(Path(__file__).resolve().parent.parent))
    from infrastructure.json_loan_repository import JsonLoanRepository
    from application_core.entities.loan import Loan
    from application_core.entities.book_item import BookItem
    from application_core.entities.patron import Patron
    from datetime import datetime, timedelta
    
    class DummyJsonData:
        def __init__(self):
            self.loans = []
            self.save_loans_called = False
    
        def save_loans(self, loans):
            self.save_loans_called = True
    
        def load_data(self):
            pass
    
    class TestJsonLoanRepository(unittest.TestCase):
        def setUp(self):
            self._json_data = DummyJsonData()
            test_patron = Patron(id=1, name="Test Patron", membership_end=datetime.now()+timedelta(days=30), membership_start=datetime.now()-timedelta(days=365))
            test_book_item = BookItem(id=1, book_id=1, acquisition_date=datetime.now()-timedelta(days=100))
            test_loan = Loan(id=1, book_item_id=1, patron_id=1, patron=test_patron, loan_date=datetime.now()-timedelta(days=10), due_date=datetime.now()+timedelta(days=4), return_date=None, book_item=test_book_item)
            self._json_data.loans = [test_loan]
            self._json_loan_repository = JsonLoanRepository(self._json_data)
    
        def test_get_loan(self):
            loan = self._json_loan_repository.get_loan(1)
            self.assertIsNotNone(loan)
            self.assertEqual(loan.id, 1)
    
        def test_get_loan_not_found(self):
            loan = self._json_loan_repository.get_loan(999)
            self.assertIsNone(loan)
    
    if __name__ == "__main__":
        unittest.main()
    ```

    The test file now uses a minimal `DummyJsonData` class with only the members that `JsonLoanRepository` needs. The imports match the project's folder structure, and the unused variables and imports are gone.

1. In the Chat view, to accept all updates, select **Keep**.

1. Run the unit tests to check that there are no obvious errors. In the terminal, from the **library** folder, run:

    ```bash
    python -m unittest discover -v tests
    ```

    The last lines should be `Ran 6 tests` and `OK`: the 4 starter tests, plus `test_get_loan` and `test_get_loan_not_found`.

1. Run the same tests with pytest. pytest runs unittest tests too, so you get the same result in a different output format. In the terminal, from the **library** folder, run:

    ```bash
    python -m pytest -v
    ```

    The last line should include `6 passed`.

1. Manually test the application. In the terminal, from the **library** folder, run:

    ```bash
    python console/main.py
    ```

    A basic test is to:

    1. Search for a patron name, enter: **one**
    1. Select a listed patron, enter: **1**
    1. Check book availability, enter: **b**
    1. Search for a book, enter: **Twenty**
    1. Check out the book, enter: **y**
    1. Quit, enter: **q**

    You should see `Book 'Book Twenty' is available for loan.`, and then a message that the book was checked out successfully.

    > **TIP**: Checking out a book updates the sample data in **library/infrastructure/Json/Loans.json**. To restore the original sample data, go to the **AccelerateDevGHCopilot** folder, run `git restore`, and then go back to the **library** folder:
    >
    > ```bash
    > cd ..
    > git restore library/infrastructure/Json
    > cd library
    > ```

### Use Copilot inline chat to create unit tests

1. Open **test_json_loan_repository.py**. Use inline chat to add a test for another method of `JsonLoanRepository`: `get_loans_by_patron_id`.

    Select the line **`class TestJsonLoanRepository(unittest.TestCase):`**, press **Ctrl+I** (macOS **⌘I**), and enter the following prompt:

    ```plaintext
    Add a test method named test_get_loans_by_patron_id. Check that get_loans_by_patron_id returns the test loan for patron ID 1, and an empty list for a patron ID that has no loans.
    ```

    Review the suggestion, and then select **Keep**.

1. Take a minute to review the new unit test.

    You should see a suggested unit test that's similar to the following code snippet:

    ```python
    class TestJsonLoanRepository(unittest.TestCase):
        # ...existing code...

        def test_get_loans_by_patron_id(self):
            loans = self._json_loan_repository.get_loans_by_patron_id(1)
            self.assertEqual(len(loans), 1)
            self.assertEqual(loans[0].patron_id, 1)

            no_loans = self._json_loan_repository.get_loans_by_patron_id(999)
            self.assertEqual(no_loans, [])
    ```

    > **NOTE**: Copilot might split this into two test methods, or add more test data, depending on the implementation.

### Configure pytest in the Testing view

Compared to unittest, pytest has some advantages, such as concise syntax, features like fixtures and parameterization, and better failure reporting. pytest makes tests easier to write and maintain, and it also runs unittest test cases.

You installed pytest in your `.venv` when you configured your lab environment. The <a href="https://marketplace.visualstudio.com/items?itemName=ms-python.python" target="_blank">Python extension for Visual Studio Code</a> adds the Testing view that runs it.

1. In the Activity Bar, select **Testing** (the beaker icon ![Screenshot showing the Testing beaker icon.](./Media/m04-pytest-flask-py.png)).

1. Select **Configure Python Tests**. If you don't see this button, because tests are already configured, open the Command Palette (**Ctrl+Shift+P**, macOS **⇧⌘P**) and run **Python: Configure Tests**.

1. Select **pytest**, and then select the **library** folder, which contains your tests.

1. Select **Run Tests** (the play button at the top of the Testing view).

    ![Screenshot showing the pytest results.](./Media/m04-pytest-configure-results-py.png)

    The Testing view lists the tests from all three test files, and all tests pass. You should have at least 7 tests: the 4 starter tests, the 2 `get_loan` tests and the `get_loans_by_patron_id` test from inline chat.

Optionally, run pytest in the terminal, from the **library** folder. Add the `-v` ("verbose") option, or the `-vv` ("very verbose") option:

```bash
python -m pytest -v
```

> **NOTE**: All the tests you have so far are unittest tests. pytest runs them without any changes, along with any pytest-style tests you add next.

For more help with pytest configuration, see <a href="https://code.visualstudio.com/docs/python/testing" target="_blank">Python testing in Visual Studio Code</a>.

### Include pytest test cases

Add pytest-style test functions with the **Agent** agent in the Chat view. Check that **Agent** is selected in the agent picker, and then add the following files from **library/tests** to the Chat context:

- `test_json_loan_repository.py`
- `test_loan_service.py`
- `test_patron_service.py`

1. Enter the following prompt:

    ```plaintext
    Add new Pytest-style test functions to the following files: test_json_loan_repository.py, test_loan_service.py, and test_patron_service.py.
    - Do not remove or rewrite existing Unittest-based test classes or methods.
    - Import pytest at the top if not already present.
    - For each file, add:
        - At least one parameterized test using @pytest.mark.parametrize.
        - At least one fixture using @pytest.fixture for reusable setup.
        - At least one test using pytest.raises for exception/assertion testing.
    - Name all new Pytest test functions with the test_ prefix.
    - Clearly separate new Pytest functions from existing Unittest classes.
    - If a fixture or parameterized test needs a dummy or mock class, define it within the file or reuse an existing one.
    - Demonstrate how Pytest makes tests more concise and expressive compared to Unittest.
    ```

1. Review the added test cases, and then select **Keep**. You run them in the next section.

## Run the unit tests using pytest

1. In the Testing view, select **Run Tests** (the play button at the top of the view).

    The Testing view now also lists the new pytest functions, so you have more tests than before.

1. Use **Fix Test Failure** to fix a failing test.

    If all tests pass, make one test fail first. For example, in **test_json_loan_repository.py**, in `test_get_loan`, change `self.assertEqual(loan.id, 1)` to `self.assertEqual(loan.id, 2)`. Save the file and run the tests again.

    In the Testing view, hover over the failing test and select **Fix Test Failure** (the sparkle icon).

    ![Screenshot showing the Fix Test Failure icon.](./Media/m04-fix-pytest-test-failure-py.png)

    Review the fix that Copilot suggests, and then select **Keep**.

    If the fix needs changes in another file, it can be easier to ask in the Chat view. Enter the following prompt:

    ```plaintext
    #codebase Provide the fix for the test failure
    ```

1. Run the tests again, and check that all tests pass.

## Save your work

Save your work in your copy on GitHub with a branch and a pull request, as in Lab 03.

1. Restore the sample data. In the terminal, from the **AccelerateDevGHCopilot** folder (run `cd ..` first if you're in the **library** folder), run:

    ```bash
    git restore library/infrastructure/Json
    ```

1. Create a branch, and commit and push your changes. In the same terminal, from the **AccelerateDevGHCopilot** folder, run:

    ```bash
    git switch -c lab04-tests
    git add .
    git commit -m "Lab 04: add unit tests"
    git push -u origin lab04-tests
    ```

1. On GitHub, create a pull request from `lab04-tests` into `main` and merge it, as in Lab 03.

1. Switch back to `main` and pull the merged changes. In the terminal, from the **AccelerateDevGHCopilot** folder, run:

    ```bash
    git switch main
    git pull
    ```

## Summary

In this exercise, you learned how to use GitHub Copilot to accelerate the development of unit tests in a Python application, and how to run the tests by using pytest. You used the **Ask** agent to examine the existing unit testing approach, and the **Agent** agent to create a new test class and unit tests. You also used inline chat to add a unit test, and **Fix Test Failure** to fix a failing test.

## Clean up

Now that you've finished the exercise, take a minute to ensure that you haven't made changes to your GitHub account or GitHub Copilot subscription that you don't want to keep. If you made any changes, revert them now.

**Next:** [Refactor existing code using GitHub Copilot](LAB_AK_05_refactor_improve_existing_code_py.md)
