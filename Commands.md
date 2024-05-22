Commands are integral to the operation of any computing system, enabling users to execute specific actions or sets of actions. They are especially beneficial for improving workflow efficiency, automating tasks, and enhancing the overall user experience.

### Application Commands
Application commands can be used to open or activate applications. By binding a single key or a combination of keys to an application, users can quickly access their frequently used applications. Should the application already be activated, Keyboard Cowboy will elevate all open windows to the top of the window stack within the current space. 

If the application is situated in a separate space, Mission Control will guide you to the appropriate location. This feature also functions seamlessly with Stage Manager. It effortlessly transitions to the appropriate window group, with the 'appropriate' in this context being the top window of the application as per the macOS window stack. Typically, this refers to the document or window you engaged with prior to switching applications.

Using Parallels as a part of your workflow? No problem, Keyboard Cowboy has got you covered. You can add the Parallels application folder as an additional application folder and Keyboard Cowboy will index them. Then, you are free to assign any keyboard shortcut of your choice to these applications, and they will work just like any other application installed on your system.

Adding additional search directories can be accessed in the Keyboard Cowboy's settings.

Finally, if it resides on a different monitor, it will be activated, brought to the forefront, and prepared for your input.

![image](https://github.com/zenangst/KeyboardCowboy/assets/57446/5968afdb-77cb-48c3-8846-ca1834f3f94a)

### Menu Bar Commands

If you want to use a menubar item that's part of the app's menu bar, you can easily do that with our menubar command. This command can also flip values on and off if the menu item's name changes when it's toggled. Plus, it lets you go as deep as you need to get to the stuff you want.
![image](https://github.com/zenangst/KeyboardCowboy/assets/57446/a6a948ed-54ff-4a41-a266-169b87aad4e8)

### URL Commands

URL commands can be used to open web pages or other web-based resources. You can decide which browser you want the URL to open in.

If you're using Safari and you've already got the website you want open, the Safari window will pop right up. Plus, it'll switch between tabs for you without any hassle.
![image](https://github.com/zenangst/KeyboardCowboy/assets/57446/6ea8cca6-d341-4790-bb51-78d5b91e10cd)

### Open Commands

When choosing folders or files to open, you have the option to designate a specific application to open the selected file. If you refrain from setting this option, macOS will automatically utilize the default application associated with that file type.

The Open Command feature is super handy when you want to quickly get to places you often use, like the Applications, Home, iCloud, Developer, or Downloads folder.

![image](https://github.com/zenangst/KeyboardCowboy/assets/57446/91092e0e-a3c8-430f-beca-049a0f70a2be)

### Keyboard Shortcuts Commands

You can pretend to press a bunch of keyboard shortcuts with the Keyboard Shortcut command. Just one tap or a series of them can set off a whole bunch of keystrokes, all prepped up to do the heavy lifting for you.

![image](https://github.com/zenangst/KeyboardCowboy/assets/57446/cef3f3a1-0023-4095-a059-b23a9fc28130)

### Shortcuts Commands

Apple's Shortcuts app is pretty much a superhero of an app, and Keyboard Cowboy? Well, it's like its trusty sidekick, always ready to lend a hand. 

Keyboard Cowboy is all set and ready to run all your cool shortcuts.

![image](https://github.com/zenangst/KeyboardCowboy/assets/57446/28de7f12-0f62-4cc7-a34c-bac7996d6afc)

### Scripts Commands

Scripts are a powerful way to automate tasks. We provide support for executing Apple Scripts, complete with an integrated memory caching feature to optimize repeated runs. Additionally, you have the flexibility to execute shell scripts.

Both variations support either having the script run inline or you can point to a script on the file system.

<img width="822" alt="image" src="https://github.com/zenangst/KeyboardCowboy/assets/57446/9d2116cf-3a4b-4de8-ac4c-29fccb410186">

### Type Commands

The type command is there to input text for you. It can be used to input text into a text field, a search field, or a text area. Or write an email signature. It can be configured with two options, either `typing` or `instant`, which are both pretty self-explanatory.

<img width="822" alt="image" src="https://github.com/zenangst/KeyboardCowboy/assets/57446/a234ba09-e6c0-44a1-87b3-db7c55bca158">

### Macros

In Keyboard Cowboy, a macro is a tool that enables you to capture and store a series of keystrokes or workflow actions that streamline repetitive tasks. Initiating the recording process is as simple as pressing the record button. Following this, select a keyboard shortcut to which your new macro will be assigned. Commence your desired operations—be it running workflows or tapping various keys. Once you’ve completed the recording, press the initial key used to start the process to conclude the session. Your tailor-made macro is now saved to the designated shortcut key, ready for use at your command.

It’s important to note that macros in Keyboard Cowboy are designed with a temporary nature in mind; they reside only in your in memory. Should you reboot your computer or restart Keyboard Cowboy, you will be greeted with a clean slate, as all macros will be cleared.

### System Commands

System commands are used to execute system-level actions, such as moving focus between open windows, showing the desktop, minimizing all open windows or invoking Mission Control.

There are a couple of different `Move Focus to Window` commands.
The first pair is `Move Focus to Next Window of Active Application` and `Move Focus to Previous Window of Active Application`. These commands will move the focus to the next or previous window of the active application, respectively.

The second pair is `Move Focus to Next Window` and `Move Focus to Previous Window`. These commands will move the focus to the next or previous window, regardless of the application. But it only applies to visible windows, meaning that if you use Stage Manager, windows are that are not apart of the current stage are not included.

Last but not least, we have the `Move Focus to Next Window (All Windows)` and `Move Focus to Previous Window (All Windows)`. These commands will move the focus to the next or previous window, regardless of the application. It includes all windows, even those that are hidden or minimized that is a part of the current Space.

All the next and previous commands wrap around, so if you get to the end of the collection, it will wrap around to the beginning.
That way, you can easily just tap away at the keys until you find the window you're looking for.

Here is a list of all available system commands:

- Activate Last Application
- Application Windows (Mission Control)
- Minimize All Open Windows
- Mission Control
- Move Focus to Next Window of Active Application
- Move Focus to Preovus Window of Active Application
- Move Focus to Next Window
- Move Focus to Previous Window
- Move Focus to Next Window (All Windows)
- Move Focus to Previous Window (All Windows)
- Move Focus to Window Upwards
- Move Focus to Window on Left
- Move Focus to Window on Right
- Move Focus to Window Downwards

- Show Desktop
