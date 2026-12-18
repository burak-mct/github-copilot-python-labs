# Enable GitHub Copilot in Visual Studio Code

This lab takes about 10 minutes.

GitHub Copilot has individual plans (including Free and Student) and organization plans. Any of them works for these labs. If you don't have a plan yet, you can use Copilot Free. For the current plans and features, see <a href="https://docs.github.com/en/copilot/get-started/plans" target="_blank">Plans for GitHub Copilot</a>.

Keyboard shortcuts are given as Windows/Linux first, then macOS.

## Set up Copilot

Complete the following steps to enable GitHub Copilot in Visual Studio Code:

1. Open Visual Studio Code.

1. Ensure that the latest version of Visual Studio Code is installed.

    The exercises require Visual Studio Code version 1.116 or later. Starting with version 1.116, GitHub Copilot is built into Visual Studio Code, so you don't need to install a separate extension.

    To check for updates, select **Manage** (the gear icon) in the lower left corner of the Visual Studio Code window, and then select **Check for Updates**. Or check the version in **Help > About** (macOS: **Code > About Visual Studio Code**).

1. On the Visual Studio Code Status Bar, to activate GitHub Copilot, hover the mouse pointer over the Copilot icon, and then select **Set up Copilot**.

    ![Screenshot showing the GitHub Copilot Settings button.](./Media/m00-github-copilot-setup.png)

    If you don't see it, open the Command Palette (**Ctrl+Shift+P**, macOS **⇧⌘P**) and run **Chat: Use AI Features with Copilot for free**.

1. On the **Sign in to use Copilot for free** page, select **Sign in**.

    The GitHub account sign in page opens in your default web browser.

1. On the GitHub sign in page, enter the GitHub account credentials that you'll be using for this exercise, and then select **Sign in**.

1. Follow the online instructions to authenticate your account and authorize access in Visual Studio Code.

    You'll be directed back to Visual Studio Code when the authentication/authorization process is complete.

## Keyboard shortcuts

The labs use these shortcuts. Come back to this table when a step names one.

| Action | Windows/Linux | macOS |
| --- | --- | --- |
| Open the Chat view | **Ctrl+Alt+I** | **⌃⌘I** |
| Open Quick Chat | **Ctrl+Shift+Alt+L** | **⇧⌥⌘L** |
| Open inline chat in the editor or terminal | **Ctrl+I** | **⌘I** |
| Open the Command Palette | **Ctrl+Shift+P** | **⇧⌘P** |
| Accept an inline suggestion | **Tab** | **Tab** |
| Dismiss an inline suggestion | **Esc** | **Esc** |

## Check your setup

1. To verify that GitHub Copilot is activated, open the Chat view.

    To open the Chat view, select **View** > **Chat**, or press **Ctrl+Alt+I** (macOS **⌃⌘I**).

1. In the Chat view, enter a short prompt such as `Hello`, and then submit the prompt.

    GitHub Copilot is activated when you receive a response. You can also hover the mouse pointer over the Copilot icon on the Status Bar to see your Copilot status and usage.

    > **NOTE**: Because GitHub Copilot is built into Visual Studio Code version 1.116 and later, it might not appear in the **Installed** section of the Extensions view. Use the Chat view to verify that Copilot is working.

Checkpoint: Copilot replies to `Hello` in the Chat view, and the Copilot icon on the Status Bar shows your active Copilot status.

**Next:** [Examine GitHub Copilot settings and user interface features](LAB_AK_01_examine_settings_interface.md)
