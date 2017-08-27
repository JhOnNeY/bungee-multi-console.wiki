By Design your folder structure needs to be as such:

Place BungeeMultiConsole.exe in a folder as a sibling to your \Servers folder:


    Servers\
    BungeeMultiConsole.exe


### Start BungeeMultiConsole.exe

# Yup. It's that easy.

when you start BungeeMultiConsole.exe, it will scan the Servers\ directory for any folders inside. Each folder will become a tab in the GUI.

e.g. running from a folder in your desktop

    Desktop
    │
    ├───MineCraft Server
    │   │   BungeeMultiConsole.exe
    │   ├───BungeeCord
    |   |       **bungeecord files**
    |   |       **bungeecord files**
    |   |       **bungeecord files**
    │   └───Servers
    │       ├───Awesome Server
    |       |    **server files**
    |       |    **server files**
    |       |    **server files**
    |       |    **server files**
    │       ├───Testspigot
    |       |    **server files**
    |       |    **server files**
    |       |    **server files**
    |       |    **server files**
    │       ├───Creative
    |       |    **server files**
    |       |    **server files**
    |       |    **server files**
    |       |    **server files**
    │       └───Factions
    |            **server files**
    |            **server files**
    |            **server files**
    |            **server files**