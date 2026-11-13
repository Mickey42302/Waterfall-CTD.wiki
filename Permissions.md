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

/gping: waterfall.command.ping

/gplugins: waterfall.command.plugins

/greload: bungeecord.command.reload

_Note: The permission node for "/greload" only works in older versions of Waterfall-CTD. The "/greload" command has been removed since it is very unstable and known to cause a whole array of issues (such as memory leaks)._

/gsudo: waterfall.command.sudo

/perms: bungeecord.command.perms

/send: bungeecord.command.send

/server: bungeecord.command.server

/waterfall:callback: waterfall.command.callback

_Note: The permission node for "/waterfall:callback" is disabled by default, as denying access to the command can cause things to break. Do not enable the permission node or change who it is assigned to unless you know what you're doing!_

**Other:**

waterfall.command.callback.output: See output messages when "/waterfall:callback" is executed.

**Groups:**

By default, regular players only have access to the "/server" command, the "/ghelp" command, and the "/waterfall:callback" command. The "/server" command allows players to travel between the servers specified in your proxy's configuration, while "/ghelp" allows players to see what commands they have access to. The "/waterfall:callback" command is used internally by Waterfall-CTD and plugins.

The permission nodes for the rest of the commands are reserved for the "admin" group.

The "waterfall.command.callback.output" permission is not granted to anyone by default, as it is intended to be used for troubleshooting. If you need to see output for "/waterfall:callback", simply enable the feature in the configuration file and grant yourself the "waterfall.command.callback.output" permission node.