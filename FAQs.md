Hi! If you have any questions about the application, you may find answers here. Cheers!

# Common troubleshooting

## Clearing application cache
In cases when your application misbehaves and crashes you could try to delete all configuration data of the app:

1. Press Win+R
2. Copy `%localappdata%\ThePBone_(Tim_Schneeberge` into the text box of the Run dialog and hit enter
3. An explorer window should popup, you can delete all folders starting with `Galaxy_Buds_Client.exe_Url_`
4. Start the app again, maybe it'll work

## How to get event (log) files
If this didn't help or you would like to submit crash report to help developer look into the problem, that will require "Event Files". Here is how to get them:

1. Check current time, start the application. Wait around 30 seconds for all invisible background processes to finish.
2. Press Win + R
3. Copy `eventvwr` into the text box of the Run dialog and hit enter
4. Event Viewer will open. Go to Windows Logs -> Application
5. According to your timeframe search for errors that concern ".NET Runtime" or ".NET Framework"
6. Check their details (bottom part of Event Viewer, first row) to confirm that they concern GalaxyBudsManager.exe
7. Using Shift+Arrow Keys select those that fall into roughly +- 1 minute from attempt to launch the application
8. Right-click and "Save selected events"
9. On multi-lingual systems there might be a popup about what language files to save. If such occurs - select English.
**Be aware that if you have that popup, after saving there might be created additional folder with the same name as evtx file. Please do not lose that if such exists**
10. Collect created files, zip archive them and use "Crash report" issue template to transfer files to developer.

# How to submit issues

## Bug report
Please use this if there are problems with application behavior or application does crash in the result of a specific action. If there is a problem with translation that requires translator attention, please open this issue with a mention @username in the text. Such mention will be passed through onto translator and person responsible for translation may or may not (Disclaimer: all translations are done as contributions that are not legally binding onto anyone) respond and fix things that you request to be fixed.

## Feature request
Please try to submit such requests according to the template, though there's probably won't be much things to ask. Still I ask you to play nice and make my life a little bit simpler, thanks a lot.

## Crash report
Please use this only if your application crashes instantly and you either:
a) would like to help developer to check on edge cases (application cache clearing fixed the problem)
b) attempt to clear application cache and reinstall it didn't bring any results

# How to help with translations
First of all, thanks. That means a lot.

0. Register here if you still don't have an account - that's mandatory.
1. Create a fork of my project, there's a button up there.
2. You will get yourself a copy that belongs to you.
3. You can do it multiple ways, but the best way to do updates if you are not familiar with Version Control Systems is via [GitHub Desktop](https://desktop.github.com/). Let's assume that you've downloaded and logged into the application.

4. Choose the repository with fork icon and confirm where on your hard drive would you like to clone it.

5. Set "To contribute to the parent project". This one doesn't really do anything unless you plan making something else from translation help.

6. Head onto where you have cloned your fork and then go down to the `Galaxy Buds Client\i18N\`. This is where all the language files are stored. 
7. Copy one that's called en.xaml into your installed application directory. That should be `C:\Program Files (x86)\Galaxy Buds Manager`.
8. After you've got a copy there, rename it into "custom_language.xaml" and restart the application. You now will get access to translator mode that will allow you to swap between application screens and ignore connection loss. That's it. Now you can translate, save the file, and use reload button to see how changes are looking. Because they may not fit in.

9. When you've finished doing that stuff and you're absolutely sure that everything looks fine. You can get back to the GitHub Desktop to save (commit) your changes.

10. Use left bottom panel to specify what you've done. You can write something along "Added a new language". Additional message is optional and not required.
11. Commit to **`master`**. After receiving a **blue** pop-up about "Push commits to the origin remote" - confirm it. Your changes to your fork are now cloud synced.
12. Now, get back to the web version of GitHub to open pull requests and propose your changes. Open main page of your fork.
13. Approximately at the middle you will see a message that will look like "This branch is N commits ahead of ThePBone:master." and a Pull Request button to the right.
14. Use the button, fill in all the details about what you've done, include a message if you'd like a little chat, and send for approval.
