Triggers are the secret sauce that makes Keyboard Cowboy such an indispensable tool. They are commands that activate specific workflows, either through keyboard shortcuts or application-based instructions.

Imagine being able to perform complex operations with a few keystrokes. With keyboard shortcut triggers, this is no longer a dream, but a reality.

Keyboard Cowboy is a tool that utilizes triggers to activate specific workflows. These triggers can be either keyboard shortcut triggers, which are sequences of keystrokes, or application triggers, which run automatically based on the user's configuration. 

Unique features include a 'passthrough' function, which allows events to reach the system events handler, and a 'Hold for X seconds' function, which requires the user to hold down a keyboard shortcut for a set period before activating a workflow.

## Triggers
<img src="https://github.com/zenangst/KeyboardCowboy/blob/main/Assets/Wiki/Triggers/TriggersIconView.png?raw=true" alt="Trigger icon" align="left" />Triggers in Keyboard Cowboy are essentially commands that are waiting to be activated. There are two main types of triggers: keyboard shortcut triggers and application triggers.

### Keyboard Shortcut Triggers
<img src="https://github.com/zenangst/KeyboardCowboy/blob/main/Assets/Wiki/Triggers/KeyboardIconView.png?raw=true" alt="Keyboard Icon" align="left" />Keyboard shortcut triggers are sequences of keystrokes that activate specific workflows when executed in the correct order. This feature offers flexibility as it allows users to define global single keystroke triggers or more complex sequences tailored to their specific needs.

![image](https://github.com/zenangst/KeyboardCowboy/assets/57446/4e3e1ec6-315c-42ab-aa19-9e129d564817)

#### Allow Repeat

This option indicates whether the command should be repeated if the key is held down. It can be useful for enabling keyboard rebindings.

#### Keep Last Partial Match

If you have multiple shortcuts that start with the same sequence and you enable 'Keep Last Partial Match', it'll keep that as the path for shortcuts until you release all the modifiers. So, as long as you keep the modifiers pressed, you can run the commands that are bundled together.

#### Leader Key
The Leader Key in Keyboard Cowboy is inspired by Vim’s mapleader concept.

Instead of triggering a shortcut immediately when a key combination is pressed, you can define a leader key that acts as a prefix — a short entry point that waits for a sequence of keys.
If the correct sequence is typed within the timeout, the associated shortcut is invoked.

If the timeout expires without a match, Keyboard Cowboy emits the leader key itself as a normal keyboard event, allowing the key to function normally in regular typing contexts.

You can have as many leader keys as you like.

> [!NOTE]
> The timeout in Keyboard Shortcut is a lot lower than in vim (250ms) and is currently not configurable.

#### Passthrough Feature
Keyboard Cowboy offers a unique feature known as 'passthrough'. When a keyboard shortcut trigger is marked as passthrough, the event that follows will always reach the system events handler. This means that Keyboard Cowboy will not intercept the event and prevent it from moving forward.

#### Hold for X Seconds
Another feature of Keyboard Cowboy is the 'Hold for X seconds' function. This feature requires the user to hold down the keyboard shortcut for a specified number of seconds before the workflow is executed. This adds an extra layer of verification to ensure that the workflow is not activated accidentally.

### Application Triggers
<img src="https://github.com/zenangst/KeyboardCowboy/blob/main/Assets/Wiki/Triggers/GenericAppIconView.png?raw=true" alt="Trigger icon" align="left" />Application triggers in Keyboard Cowboy work as an automation tool. Depending on your configuration, these triggers can automatically run when you launch or quit an application, or when an application becomes the front-most application on your screen.

![image](https://github.com/zenangst/KeyboardCowboy/assets/57446/42713c83-47fe-4d53-9f19-2a863f3f9d3e)

Support is available for adding multiple applications as triggers.

### Snippet Triggers

Snippet triggers are sequences of characters that activate specific workflows when typed.

![Screenshot 2025-02-20 at 12 59 36](https://github.com/user-attachments/assets/15fce41e-6f58-4453-a9ab-abea593b4ea0)

### Future Developments
Keyboard Cowboy is continuously evolving, with plans to introduce more contextual triggers in the future. This will further enhance the user's ability to customize their workflows and improve their overall productivity.
