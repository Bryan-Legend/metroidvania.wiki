# Dev Console

Press the ` or ~ key when the game is running to open the developer console.

## Dev Console Features
- Commands
- Variables (static & instance)
- Tab completion
- Command history saved in playerprefs (access w/ up & down arrows)
- Mousewheel scroll back
- Available via Telnet or RCON protocols (for servers and console dev kits)
- Binding keys to console commands
- Exposing content of the unity debug console
- Logging to disk (Disabled for perf)
- Navigating game objects in a JS console fashion (WIP)

## Console Commands

Run **Help** to list available commands.

Each command is a static C# method with a ConsoleCommand attribute attached. Optional parameters are supported. If the first argument is of type GameObject then a string game object name can be used as the parameter value (this is often used for NPCs).

        [ConsoleCommand(Description = "Exit the game.")]
        public static void Exit()
        {
            Console.Write("Thank you for playing.");
            Application.Quit();
        }


## Console Variables

Type **vars** to list all console variables.

Console variables can either be static variables or registered singleton variables. Console variables can be viewed and set at runtime via the console. If a console variable is not static it needs to be registered using the ConsoleVariable.Scan method.

        [ConsoleVariable]
        public static bool Logging = false;

        [ConsoleVariable]
        public CameraMode CameraMode = CameraMode.Player;

        void Start()
        {
            Instance = this;
            ConsoleVariable.Scan(this);
        }


## Bindings

Bindings can be used to add a hotkey to any console command. Run **bindlist** to list key bindings bindings.

Use **bind** and **unbind** commands to control them. Bindings are saved in binding.cfg in the main game directory.


