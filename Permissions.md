This page provides the permission nodes used by Waterfall-CTD. Unlike BungeeCord, a permission node is included for the "/bungee" command. This provides better security, as regular players will not be able to use the command and see the version you have installed.

**Commands:**

/alert: bungeecord.command.alert

/alertraw: bungeecord.command.alertraw

/bungee: bungeecord.command.bungee

/end: bungeecord.command.end

/find: bungeecord.command.find

/ip: bungeecord.command.ip

/ghelp: waterfall.command.help

/gkick: bungeecord.command.kick

/gkickall: waterfall.command.kickall

/glist: bungeecord.command.list

/greload: bungeecord.command.reload

/gsudo: waterfall.command.sudo

/perms: bungeecord.command.perms

/send: bungeecord.command.send

/server: bungeecord.command.server

/waterfall:callback: waterfall.command.callback

_Warning: Removing the permission node for "/waterfall:callback" can cause things to break. Do not change who it is assigned to unless you know what you're doing!_

**Other:**

waterfall.command.callback.output: See output messages when "/waterfall:callback" is executed.

**Groups:**

By default, regular players only have access to the "/server" command, the "/ghelp" command, and the "/waterfall:callback" command. The "/server" command allows players to travel between the servers specified in your proxy's configuration, while "/ghelp" allows players to see what commands they have access to. The "/waterfall:callback" command is used internally by Waterfall-CTD.

The rest of the permission nodes are reserved for the "admin" group. The only exception is "waterfall.command.callback.output", as it is intended to be used for troubleshooting (not to be confused with "waterfall.command.callback"). By default, it is not granted to anyone.