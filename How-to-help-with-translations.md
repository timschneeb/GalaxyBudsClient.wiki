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
