# Examine GitHub Copilot settings and user interface features

This exercise takes about 25 minutes.

Visual Studio Code provides a seamless and customizable GitHub Copilot experience for developers. In this exercise you examine GitHub Copilot settings and explore the GitHub Copilot user interface in Visual Studio Code.

> **IMPORTANT**: You need your own GitHub account with access to GitHub Copilot. Any Copilot plan works: individual plans (including Free and Student) and organization plans. See <a href="https://docs.github.com/en/copilot/get-started/plans" target="_blank">Plans for GitHub Copilot</a>.

## Before you start

- Complete [Configure your lab environment](LAB_AK_00_configure_lab_environment_py.md) and [Enable GitHub Copilot in Visual Studio Code](LAB_AK_00_enable_github_copilot_in_visual_studio_code.md).

## Exercise scenario

You're a developer working in the IT department of your local community. The backend systems that support the public library were lost in a fire. Your team needs to develop a temporary solution to help the library staff manage their operations until the system can be replaced. Your team chose GitHub Copilot to accelerate the development process.

This exercise includes the following tasks:

1. Examine GitHub Copilot settings in Visual Studio Code.
1. Explore the GitHub Copilot user interface in Visual Studio Code.

## Examine GitHub Copilot settings in Visual Studio Code

GitHub Copilot settings are split between your GitHub account and the Visual Studio Code environment. In Visual Studio Code, settings enable you to configure the behavior of GitHub Copilot. Starting with VS Code 1.116, GitHub Copilot is a built-in extension, so you no longer need to install a separate extension to use its features. In your GitHub account, settings enable you to manage your GitHub Copilot subscription, configure the retention of prompts and suggestions, and allow or block suggestions matching public code.

> **NOTE**: The GitHub Copilot settings described in this section are specific to the Visual Studio Code environment. If you use GitHub Copilot in other environments, such as GitHub Codespaces or JetBrains IDEs, there may be other settings that are specific to those environments. Visual Studio Code's settings editor organizes Copilot settings across several categories, including Code Editing, Chat, Agent, and Inline Chat settings.

### Enable or disable GitHub Copilot features in Visual Studio Code

GitHub Copilot in Visual Studio Code is enabled by default when you activate a plan. However, you can temporarily disable GitHub Copilot features if you need to, and then re-enable them when you're ready.

Use the following steps to complete this section of the exercise:

1. Open a new instance of Visual Studio Code.

1. On the bottom status bar, select the GitHub Copilot icon.

    The Copilot status menu opens with options to manage GitHub Copilot features, including the ability to modify inline suggestions, index your codebase, and sync your session data.

1. Expand the **Inline Suggestions** section.
    
    Notice you can:
    - Disable inline suggestions globally or for the current file's language. 
    - Modify the **Eagerness** setting to adjust how proactively the AI offers suggestions. 
    - You can also use the **Snooze** button to temporarily pause inline suggestions for five-minute increments, and then select **Cancel Snooze** to resume them.

1. To open the Chat view, select the **Toggle Chat** icon to the right of the **Quick Access** search bars. Or select **View > Chat**, or press **Ctrl+Alt+I** (macOS **⌃⌘I**).

     The Chat window is where you can interact with GitHub Copilot using natural language prompts. You can ask questions, request code suggestions, or get help with specific tasks.

### Examine settings for the GitHub Copilot Chat extension

Default settings are configured for you when you activate GitHub Copilot in Visual Studio Code. The settings for GitHub Copilot are organized under the Chat label. You can customize settings for GitHub Copilot using Visual Studio Code's settings tab.

Use the following steps to complete this section of the exercise:

1. In the Chat view, select the three dots in the top right corner of the Chat view, and then select **Settings**.

    The Visual Studio Code settings editor opens, filtering options with the GitHub Copilot Chat feature.

1. Take a moment to review how the GitHub Copilot settings are organized.

    Notice that the left side of the settings editor shows the settings organized into sections, including a section for Chat. The right side of the screen shows the settings for the selected section (all settings are displayed when no section is selected). You can use the search bar at the top of the settings editor to filter settings by keyword.

1. Observe the options under the **Chat** section.

    Notice that the settings list is filtered for GitHub Copilot Chat settings only.

    The GitHub Copilot Chat extension has a long list of available settings and it's updated regularly. The GitHub Copilot Chat extension also includes preview and experimental settings that are subject to change and could be discontinued. The preview and experimental settings are included at the end of the list and they're tagged as either **Preview** or **Experimental**.

1. Take a couple of minutes to review the settings for GitHub Copilot Chat.

    We recommend keeping the default settings during this training. This helps to ensure that you have the expected experience when working through the exercises. When you have completed the training, you can experiment with these settings to customize your experience.

1. In the search bar at the top of the settings editor, search for `github.copilot.enable`.

    You should now see the setting that enables or disables GitHub Copilot completions for specific languages.

1. In the list of languages, select **markdown**.

    The default value for Markdown is set to **false**. This means that GitHub Copilot completions are disabled for Markdown files.

1. To enable GitHub Copilot for Markdown files, select **Edit Item** (pencil icon), select **false**, change the value to **true**, and then select **OK**.

    You can now use GitHub Copilot to help you author or update Markdown files. For example, GitHub Copilot can generate code completion suggestions when you're working on project documentation.

1. Close the Visual Studio Code settings editor.

## Explore the GitHub Copilot user interface in Visual Studio Code

Visual Studio Code seamlessly integrates GitHub Copilot's AI features into your development environment.

GitHub Copilot's features are organized into the following categories:

- Agents: An agent is an AI assistant that works autonomously to complete a coding task. Give it a high-level goal, and it breaks the goal into steps, edits files across your project, runs commands, and self-corrects when something goes wrong. Agents can run locally, in the background, or in the cloud.

- Natural language chat: Visual Studio Code works with GitHub Copilot to provide multiple chat interfaces: Chat view, Quick Chat, and Inline Chat. The Chat view has three built-in agents (Ask, Plan, and Agent). You can switch between them in the agent picker during a conversation.

- Inline suggestions: GitHub Copilot provides two kinds of inline suggestions as you type. Ghost text suggestions provide dimmed code suggestions at your current cursor location. Next edit suggestions (NES) predict both the location and content of your next edit based on changes you're already making.

- Smart actions: GitHub Copilot automates common tasks with Smart actions to eliminate repetitive prompt writing.

GitHub Copilot's productivity features are easy to access and fit seamlessly into your workflow without interrupting your coding experience.

### Explore the Chat view features

Visual Studio Code's Chat view provides a comprehensive interface for interacting with GitHub Copilot. The Chat view is a unified experience that supports the Ask, Plan, and Agent agents, so you can switch between asking questions, planning a task, and running an agent all within the same conversation. The Chat view also provides features for managing your chat sessions, such as saving and loading chat history, adding context to your chats, and selecting different models for generating responses.

Use the following steps to complete this section of the exercise:

1. To toggle the Chat view from open to closed, select the **Toggle Chat** button (or press **Ctrl+Alt+I**, macOS **⌃⌘I**).

    The default location for the Chat view is the Secondary Side Bar on the right side of the Visual Studio Code window. A **Views and More Actions** button (three dots on the top menu of the Chat view) can be used to open a context menu with options for moving the Chat view to different locations, opening the Chat view in an editor tab, or opening it in a separate window.

1. Take a few minutes to examine the Chat view interface.

    Starting from the top and moving down, the Chat view includes the following interface elements:

    - Chat view toolbar: The Chat view toolbar is located in the top right corner of the Chat view. You can use the toolbar to manage the chat history, start a new chat, open the Chat view in another location, or hide the Chat view. Hover your mouse pointer over the toolbar button icons to see a description.

    - Chat response area: The Chat response area is the space below the Chat view toolbar where GitHub Copilot displays responses. Responses include code suggestions, explanations, interactive elements, and other information related to your prompt.

    - Prompt textbox: The prompt textbox is where you enter your prompts. You can use this text box to ask GitHub Copilot questions about your codebase, request code suggestions, or ask for help with specific tasks.

    - Add Context button: The Add Context button is located in bottom section of the Chat view. You can use this button search for resources that add context to Chat session. The resources can be anything from internal project files to public repositories on GitHub that are external to your organization.

    - Agent picker: Use the agent picker to choose the built-in agent for your chat. Based on your specific needs, you can choose between:

        - **Ask**: Use Ask to ask GitHub Copilot questions about your codebase. You can use Ask to explain code, suggest changes, or provide information about the codebase.
        - **Plan**: Use Plan to plan code changes in your workspace before implementing them. When you select Plan, GitHub Copilot provides a structured response that breaks down the task into smaller steps, helping you understand the overall approach before any code changes are made. Plan is usually reserved for highly complex tasks.
        - **Agent**: Use Agent to run GitHub Copilot as an agent. You can use GitHub Copilot to run commands, execute code, or perform other tasks in your workspace.

    - Pick Model menu: You can use the Pick Model menu to select the model that GitHub Copilot uses to generate responses. Model selections may be limited based on your GitHub Copilot subscription, your GitHub Copilot settings, and the models available in your region.

    - Configure Tools button: You can use the Configure Tools button to manage tools that GitHub Copilot can use when you select Agent. For example, you can use the Configure Tools menu to connect GitHub Copilot to your codebase, terminal, or other resources that an agent might need to access when performing a task.

    - Start Voice Chat button: The microphone button in the Chat input area starts a voice chat session with GitHub Copilot. Voice Chat requires the **VS Code Speech** extension to be installed (the microphone icon does not appear if the VS Code Speech extension isn't installed). When a voice session is active, your spoken input is transcribed and submitted as a chat prompt.

    - Send button: The Send button is located to the right of the Pick Model menu. You can use this button to submit your prompt to GitHub Copilot and receive a response. The menu includes several options for how your prompt is submitted.

    - Set Delegate Session menu: The Set Session Target menu is located in the bottom left corner of the Chat view. You can use this menu to select where the agent runs. For example, you can select to run the agent locally in the VS Code editor, run the agent in the background using Copilot CLI, run the agent remotely in the cloud, or use a third-party agent harness and SDK such as Anthropic's Claude.

    - Set Permissions button: The Set Permissions button is located to the right of the Delegate Session button. You can use this button to manage permissions for the current chat session. For example, you can use this menu to allow or restrict GitHub Copilot's access to your codebase, terminal, or other resources.

1. In the Chat view, select **Ask** in the agent picker, and set the model to **Auto**. Copilot Free uses **Auto** only.

    The Ask agent is designed for asking questions and generating code suggestions. You can use the Ask agent to explain code, suggest changes, or provide information about your codebase.

1. Use the Prompt textbox to enter the following prompt, and then submit the prompt:

    ```text
    Create a Python console app that prints Hello World to the console.
    ```

1. Take a minute to review the response.

    Notice that GitHub Copilot's response provides instructions for creating a console app, but doesn't offer to complete the task on your behalf.

1. Create the console app yourself in a new folder. Use the folder and file names below, even if Copilot's response suggests other names, so that the rest of this exercise matches.

    Create the app **outside** your labs repository, so that these practice files don't end up in your copy of the labs.

    1. If Visual Studio Code has your labs repository open, select **File > New Window** first. Your labs window stays open, and you do the rest of this exercise in the new window.

    1. Select **File > Open Folder**.

    1. In the dialog, go to your home folder or your Documents folder. Create a folder named `hello-copilot`. You can use the dialog's new folder button, or your file manager.

    1. Select the `hello-copilot` folder, and then open it.

        If Visual Studio Code asks whether you trust the authors of the files in this folder, select **Yes, I trust the authors**.

    1. In the Explorer view, hover over the **HELLO-COPILOT** heading, select the **New File** icon, type `hello.py`, and then press **Enter**.

    1. Add the following line of code to `hello.py`, and then save the file (**Ctrl+S**, macOS **⌘S**):

        ```python
        print('Hello World')
        ```

    > **NOTE**: Create `hello.py` in Visual Studio Code rather than with a terminal command such as `echo "print('Hello World')" > hello.py`. In Windows PowerShell 5.1, that command saves the file as UTF-16, and Python can't run the file.

### Explore the Quick Chat features

The Quick Chat window is a simplified interface for interacting with GitHub Copilot. It provides a quick way to ask questions, request code suggestions, or get help with specific tasks without leaving the code editor.

Use the following steps to complete this section of the exercise:

1. Open Visual Studio Code's Chat menu.

    The Chat menu includes options such as:

    - Open Chat: **Ctrl+Alt+I** (macOS **⌃⌘I**)
    - Open Inline Chat: **Ctrl+I** (macOS **⌘I**)
    - Open Quick Chat: **Ctrl+Shift+Alt+L** (macOS **⇧⌥⌘L**)

1. Press **Ctrl+Shift+Alt+L** (macOS **⇧⌥⌘L**) to open the Quick Chat window.

    By default, the Quick Chat window opens at the top center of the Visual Studio Code window.

1. Notice that the Quick Chat window provides a subset of the options provided by the Chat view.

1. Use the Quick Chat window to submit the following prompt:

    ```text
    Tell me about the hello.py file
    ```

1. Take a moment to review the response.

    You didn't tell GitHub Copilot which file you mean, so it has to find it first. Copilot might search your workspace and read `hello.py` by itself, and then describe it. Or it might ask you to add the file to the context.

1. To add `hello.py` to the Quick Chat context, drag-and-drop the `hello.py` file from the Explorer view to the very top of the Quick Chat window.

1. Notice that the Quick Chat window now includes **hello.py** just below the prompt textbox.

    > **TIP**: Adding context to the Chat helps GitHub Copilot provide more relevant responses. When adding project files to the Chat context, it's often easier to use a drag-and-drop operation rather than the Add Context button.

1. Scroll to the top of the Quick Chat window and resubmit the same prompt:

    ```text
    Tell me about the hello.py file
    ```

1. Compare the new response with the first one.

    With `hello.py` in the context, Copilot doesn't have to search for the file, and it focuses on exactly that file. The answer is usually more direct and more specific, for example what the code does and how to run it. Adding context matters even more in large projects with many similar files.

1. In the top-right corner of the Quick Chat window, select **Open in Chat View**.

    Notice that the Quick Chat window closes and the Chat view opens with responses that appeared the Quick Chat window. If the Chat view doesn't display the Quick Chat session, use the Chat menu to open the Quick Chat window, and then select **Open in Chat View**.

    Switching to the Chat view is useful when you need to extend and manage a chat session that started in the Quick Chat window.

    > **TIP**: The Quick Chat window is great for quick questions and simple tasks. However, if you want a more dedicated Chat environment, you should use the Chat view.

### Try Inline Chat

Inline Chat lets you interact with GitHub Copilot directly in the code editor without switching to the Chat view. When you have a file open in the editor, you can press **Ctrl+I** (macOS **⌘I**) to open a chat prompt at your cursor position and describe a change. VS Code shows the suggested edits as a diff inline in the editor. Use **Keep** or **Undo** to accept or reject the changes.

Use the following steps to complete this section of the exercise:

1. Open `hello.py` in the code editor, replace the existing code with the following code, and then save the file:

    ```python
    def main():
        print("Hello World")


    if __name__ == "__main__":
        main()
    ```

1. Place the cursor inside the `main()` function, for example at the end of the `print` line.

1. Press **Ctrl+I** (macOS **⌘I**).

    The inline chat prompt opens in the editor, at the cursor.

1. Type the following prompt, and then press **Enter**:

    ```text
    add a docstring
    ```

1. Review the suggested change in the editor, and then select **Keep**.

    The `main()` function now has a docstring, a short description in triple quotes on the line after `def main():`.

You can also add a code selection or file to an existing Chat session without opening Inline Chat. Right-click selected code in the editor and choose **Add Selection to Chat**, or right-click a file in the Explorer and choose **Add File to Chat**. This attaches the code or file as context in the Chat view, so you can ask questions or request edits that reference it.

> **NOTE**: To learn more about Inline Chat, search for `inlineChat` in the settings editor. For example:
>
> - `inlineChat.askInChat`: When a file belongs to an active chat editing session, **Ctrl+I** (macOS **⌘I**) opens **Ask in Chat** in the Chat view instead of inline chat, so your prompt uses the full conversation context. Set this setting to `false` to turn that off.
> - `inlineChat.defaultModel`: Sets the default model for inline chat.
> - `inlineChat.affordance` (experimental): Shows a visual hint for inline chat when you select text in the editor.

### Compare the Chat view's Ask and Agent agents

The Chat view has three built-in agents: **Ask**, **Plan**, and **Agent**. You choose one in the agent picker. Ask is designed for asking questions and generating code suggestions. Agent is designed for autonomous coding tasks where Copilot can search your workspace, edit files, run terminal commands, and use tools. Plan is designed for planning complex tasks by breaking them down into smaller steps.

Use the following steps to complete this section of the exercise:

1. Open `hello.py` in the code editor.

    It contains the `main()` function from the previous section.

1. Ensure that you have the Chat view open, and select **Ask** in the agent picker.

1. In the editor, select the whole `main()` function, from `def main():` to the `print` line.

    Notice that the Chat view context is updated to specify the selected code lines in the `hello.py` file.

1. In the Chat view, enter the following prompt:

    ```text
    Add a function add(a, b) that returns the sum of a and b. In main(), call add(2, 3) and print the result.
    ```

1. Take a minute to review response displayed in the Chat view.

    Notice that the response includes a code snippet. When you hover the mouse pointer over the code, the Chat view displays buttons in the upper right corner of the code that provide the following options:

    - **Apply**: Use this option to apply the suggested code update to `hello.py`.
    - **Insert at Cursor**: Use the Insert at Cursor option to insert the suggested code update at the current cursor position in the editor.
    - **Copy**: Use the Copy option to copy the suggested code update to the clipboard.

    You could use one of these options to apply the suggested code update, but for this exercise, you use Agent to apply the update directly.

1. In the agent picker, select **Agent**.

1. In the editor, select the `main()` function again.

    The selection from the earlier step might no longer be attached to the chat.

1. Submit the following prompt:

    ```text
    Add a function add(a, b) that returns the sum of a and b. In main(), call add(2, 3) and print the result.
    ```

1. Take a minute to review the updates suggested in the code editor.

    Notice the following:

    - With Agent selected, Copilot applies edits directly to your files. The code editor displays a *Diff-style* view that shows the changes, similar to the Diff view used in GitHub pull requests.
    - The code editor displays **Keep** and **Undo** buttons that you can use to apply or reject the changes made to the code.
    - The code editor displays additional buttons that can be used to manage the suggested edits.

    In addition to the edit controls displayed in the editor tab, the Chat view displays a **Keep** button that you can use to apply all edits and an **Undo** button to cancel the edits, and an abbreviated description of the suggested update.

1. In the Chat view, select **Keep** to apply all suggested code updates.

    `hello.py` now has an `add()` function, and `main()` prints the result of `add(2, 3)`. Your code might look slightly different, for example the order of the functions or the docstrings.

> **NOTE**: When you use Agent, Copilot may also run terminal commands, search your workspace for context, and use other tools autonomously. By default, Copilot asks for your approval before running terminal commands. To conserve GitHub Copilot resources, this exercise uses a simple prompt that only requires file edits.

### Explore code completion and next edit suggestions

GitHub Copilot provides two kinds of inline suggestions as you type:

- **Ghost text suggestions (code completions)**: Dimmed text appears at your current cursor position suggesting the completion of the current line or a block of new code.
- **Next edit suggestions (NES)**: Copilot predicts both the location and content of your next edit based on the changes you're already making. A gutter arrow appears to indicate where the next suggested edit is located.

Both features are enabled by default and can be configured via the GitHub Copilot status menu in the Status Bar.

#### Explore ghost text code completions

Use the following steps to complete this section of the exercise:

1. With the `hello.py` file open in the code editor, place the cursor on the empty line just above `if __name__ == "__main__":`.

1. Type the following line, and then press **Enter**:

    ```python
    def subtract(a, b):
    ```

    After a moment, GitHub Copilot suggests the body of the function as dimmed ghost text, such as `return a - b`. The function name and the parameters tell Copilot what the code should do.

1. To accept the code completion suggestion, press **Tab**.

    The code in the editor is updated to include the suggested code.

    Copilot might then suggest more code. You can press **Tab** to accept a suggestion, press **Esc** to reject it, or keep typing your own code.

#### Explore next edit suggestions (NES)

Next edit suggestions predict your next code edit based on changes you've already made. For example, if you rename a variable on one line, NES suggests updating the same variable name on other lines.

Use the following steps to complete this section of the exercise:

1. Ensure that you have the `hello.py` file open in the code editor.

1. Replace all of the code in `hello.py` with the following code snippet:

    ```python
    import random


    def main():
        print("Generate equations for addition and subtraction:")
        for i in range(5):
            num1 = random.Random().randint(1, 100)
            num2 = random.Random().randint(1, 100)
            print(f"{num1} + {num2} = {num1 + num2}")
            print(f"{num1} - {num2} = {num1 - num2}")


    if __name__ == "__main__":
        main()
    ```

    This code has a deliberate inefficiency: it creates a new `random.Random()` object for every number. Leave it as it is. The Review smart action finds it at the end of this exercise.

1. In the code editor, in the line `num1 = random.Random().randint(1, 100)`, select the variable name **num1**.

1. To change the variable name, type **position1**

1. Look for the next edit suggestions.

    You should see a next edit suggestion to update the variable name **num1** to **position1** on another line of code in the `main()` function. Suggestions appear one at a time, so you might not see every line at once.

1. Look for an arrow indicator in the left gutter of the editor.

1. To see a list of options for the next edit suggestions, hover the mouse pointer over the arrow.

    You should see options that include accepting or rejecting the next suggestion(s).

1. Press **Tab** to accept the suggestion.

    If the suggestion is at your cursor, one **Tab** accepts it. If it's somewhere else in the file, the first **Tab** moves the cursor to it, and the second **Tab** accepts it. After you accept, Copilot might suggest related edits on other lines.

    NES helps you stay in the flow of coding by predicting related changes you need to make. Suggestions might span a single symbol, an entire line, or multiple lines, depending on the scope of the change.

1. Make sure that every **num1** in the `main()` function is now **position1**. Accept more suggestions, or rename the rest yourself.

### Access Smart Actions

Smart Actions are a set of predefined actions that are available when you right-click code in the editor. You can use Smart Actions to quickly perform common tasks in Visual Studio Code without having to write prompts.

Use the following steps to complete this section of the exercise:

1. Ensure that you have the `hello.py` file open in the code editor.

1. In the code editor, select the `main()` function, right-click the selected code, and then select **Explain**.

1. Take a minute to consider the results of the smart action.

    Notice that the Explain smart action constructs a prompt that's based on the code selection and submits the prompt in the Chat view.

    The explanation includes a detailed description of the selected code, and may include suggested updates. For example, the explanation may include a suggestion to update the use of `random.Random`.

    The Explain smart action isn't designed as a code review tool. You could make updates based on its suggestions, but there is another option. The **Review** smart action.

1. Right-click the selected code again, and then select **Review**.

    You can use the Review smart action to get suggestions for improving your code, such as suggestions for improving code quality, security, performance, and adherence to best practices.

    Even if the Explain smart action didn't catch the issue above, the Review smart action should.

1. Review the suggested updates provided by the Review smart action.

    The review comments appear inline in the editor and in the **Comments** panel.

    The Review smart action should recommend creating a single `random.Random` instance outside the loop, or using the `random.randint` module function. It may also suggest a more descriptive variable name than `position1`.

## Summary

In this exercise, you examined GitHub Copilot settings and explored the GitHub Copilot user interface in Visual Studio Code. You configured Copilot settings and explored the Chat view, including Ask for questions and Agent for autonomous code edits. You used Quick Chat for lightweight interactions and used Inline Chat to add a docstring in the editor. You also used ghost text code completions and next edit suggestions (NES) to accelerate coding, and applied Smart Actions such as Explain and Review to analyze and improve your code.

## Clean up

Now that you've finished the exercise, take a minute to ensure that you haven't made changes to your GitHub account or GitHub Copilot subscription that you don't want to keep. If you made any changes, revert them now.

You can delete the `hello-copilot` folder. The other labs don't use it.

**Next:** [Analyze and document code using GitHub Copilot](LAB_AK_02_analyze_document_code_py.md)
