## Commands & Permissions:

Below is a list of all commands and permissions used by AnimatedArchitecture.

In the table, there are three types of parameters that may be used in a command:


- `<parameter>`: Required parameters.
- `[parameter]`: Optional parameters.
- `{parameter}`: Parameters that are optional when executing the command using the GUI, but required when executing the 
command using the chat.

Whenever a command accepts a "structure" parameter, you can either specify the name of the structure, or its unique ID. 
When more than 1 structure has the same name, you may be prompted to select the structure you want to use.

Several commands have a user permission and an admin permission that starts with 
`animatedarchitecture.admin.bypass.attribute`. For these commands, the user permission is required to execute the 
command normally, and the admin permission is required to bypass the ownership check for the target structure.
This means that using the admin permission will allow you to execute the command on any structure, even those that you 
do not own.

<table>
  <tr>
    <td><b>
Command
    </b></td>
    <td><b>
Permission
    </b></td>
    <td><b>
Explanation
    </b></td>
  </tr>

  <tr>
    <td>
<code>/AnimatedArchitecture addowner &lt;player&gt; [level] {structure}</code>
    </td>
    <td><b>
animatedarchitecture.user.addowner<br>
animatedarchitecture.admin.bypass.addowner
    </b></td>
    <td>
Adds another player as co-owner to a structure.

The level parameter can be either `admin` or `user`, though these levels may be localized. 
If it is not specified, the level will be `user`.

Admins can modify the structure, while users can only use the structure.
    </td>
  </tr>

  <tr>
    <td>
<code>/AnimatedArchitecture cancel</code>
    </td>
    <td><b>
animatedarchitecture.user.base
    </b></td>
    <td>
Cancels a process (such as structure creation) that is currently waiting for your input.
    </td>
  </tr>

  <tr>
    <td>
<code>/AnimatedArchitecture confirm</code>
    </td>
    <td><b>
animatedarchitecture.user.base
    </b></td>
    <td>
Confirms a process (such buying a structure) that is currently waiting for your input.
    </td>
  </tr>

  <tr>
    <td>
<code>/AnimatedArchitecture debug</code>
    </td>
    <td><b>
animatedarchitecture.admin.debug
    </b></td>
    <td>
Prints the debug information to the console.

Please do this if you encounter a bug, and send the output to the developer along with a description of the bug.
    </td>
  </tr>

  <tr>
    <td>
<code>/AnimatedArchitecture delete &lt;structure&gt;</code>
    </td>
    <td><b>
animatedarchitecture.user.delete<br>
animatedarchitecture.admin.bypass.attribute.delete
    </b></td>
    <td>
Deletes a structure.
    </td>
  </tr>

  <tr>
    <td>
<code>/AnimatedArchitecture info &lt;structure&gt;</code>
    </td>
    <td><b>
animatedarchitecture.user.info<br>
animatedarchitecture.admin.bypass.attribute.info
    </b></td>
    <td>
Shows information about a structure in the chat and highlights the location of the structure in the world.
    </td>
  </tr>

  <tr>
    <td>
<code>/AnimatedArchitecture inspectpowerblock</code>
    </td>
    <td><b>
animatedarchitecture.user.inspect<br>
animatedarchitecture.admin.bypass.attribute.inspect
    </b></td>
    <td>
Allows you to inspect a location in a world and see if there are any power blocks there, and, if so, which structure(s) 
it belongs to.
    </td>
  </tr>

  <tr>
    <td>
<code>/AnimatedArchitecture liststructures [name]</code>
    </td>
    <td><b>
animatedarchitecture.user.liststructures<br>
animatedarchitecture.admin.bypass.attribute.liststructures
    </b></td>
    <td>
Lists all structures that you own in chat. If the name parameter is specified, only structures with that name will be 
listed.
    </td>
  </tr>

  <tr>
    <td>
<code>/AnimatedArchitecture lock &lt;status&gt; &lt;structure&gt;</code>
    </td>
    <td><b>
animatedarchitecture.user.lock<br>
animatedarchitecture.admin.bypass.attribute.lock
    </b></td>
    <td>
Locks or unlocks a structure.

The status parameter can be "true", "yes", or "on" to enable the lock, or "false", "no", or "off" to disable the lock.
    </td>
  </tr>

  <tr>
    <td>
<code>/AnimatedArchitecture menu [player]</code>
    </td>
    <td><b>
animatedarchitecture.user.base<br>
animatedarchitecture.admin.bypass.attribute.menu
    </b></td>
    <td>
Opens the AnimatedArchitecture GUI.

If the user has the admin bypass permission, an optional player parameter can be specified to open the GUI for that 
specific player.
    </td>
  </tr>

  <tr>
    <td>
<code>/AnimatedArchitecture movepowerblock &lt;structure&gt;</code>
    </td>
    <td><b>
animatedarchitecture.user.relocatepowerblock<br>
animatedarchitecture.admin.bypass.attribute.relocatepowerblock
    </b></td>
    <td>
Moves the power block of a structure to a new location.
    </td>
  </tr>

  <tr>
    <td>
<code>/AnimatedArchitecture newstructure &lt;type&gt; [name]</code>
    </td>
    <td><b>
animatedarchitecture.user.base<br>
animatedarchitecture.user.create.&lt;type&gt;
    </b></td>
    <td>
Creates a new structure.

The type parameter can be any of the structure types that are registered in the game. By default, this plugin comes with
the following types:
<ul>
<li><code>BigDoor</code></li>
<li><code>Clock</code></li>
<li><code>Drawbridge</code></li>
<li><code>Flag</code></li>
<li><code>GarageDoor</code></li>
<li><code>Portcullis</code></li>
<li><code>RevolvingDoor</code></li>
<li><code>SlidingDoor</code></li>
<li><code>Windmill</code></li>
</ul>

If the name parameter is omitted, the name of the structure will need to be specified later.
    </td>
  </tr>

  <tr>
    <td>
<code>/AnimatedArchitecture removeowner &lt;player&gt; {structure}</code>
    </td>
    <td><b>
animatedarchitecture.user.removeowner<br>
animatedarchitecture.admin.bypass.attribute.removeowner
    </b></td>
    <td>
Removes a player from the list of owners of a structure.

Without admin bypass permission, the player must have a higher rank of ownership than the player they are trying to 
remove. So an `admin` cannot remove another `admin`; only the original creator can, but either can remove a `user`.
    </td>
  </tr>

  <tr>
    <td>
<code>/AnimatedArchitecture restart</code>
    </td>
    <td><b>
animatedarchitecture.admin.restart
    </b></td>
    <td>
Restarts the plugin.

This will reload the configuration file and reinitialize many of the plugin's internal systems.

Any new structures types that may have been installed since the plugin was last started will be registered, but any that 
have been removed will not be unregistered.
    </td>
  </tr>

  <tr>
    <td>
<code>/AnimatedArchitecture setblockstomove &lt;amount&gt; {structure}</code>
    </td>
    <td><b>
animatedarchitecture.user.base<br>
animatedarchitecture.admin.bypass.attribute.blockstomove
    </b></td>
    <td>
Sets the number of blocks that a structure will move when it is activated. Only applies to structure types that move in
a straight line, such as sliding doors and portcullises.
    </td>
  </tr>

  <tr>
    <td>
<code>/AnimatedArchitecture setname &lt;name&gt;</code>
    </td>
    <td><b>
animatedarchitecture.user.base
    </b></td>
    <td>
Sets the name of a structure during creation if the name parameter was omitted from the creation command.
    </td>
  </tr>

  <tr>
    <td>
<code>/AnimatedArchitecture setopendirection &lt;direction&gt; {structure}</code>
    </td>
    <td><b>
animatedarchitecture.user.base<br>
animatedarchitecture.admin.bypass.attribute.opendirection
    </b></td>
    <td>
Sets the direction that a structure will open when it is activated. 

May not apply to all structure types.
    </td>
  </tr>

  <tr>
    <td>
<code>/AnimatedArchitecture setopenstatus &lt;status&gt; {structure}</code>
    </td>
    <td><b>
animatedarchitecture.user.base<br>
animatedarchitecture.admin.bypass.attribute.openstatus
    </b></td>
    <td>
Sets the open status of a structure. This is the state the plugin will assume the structure is in currently, so changing
this will not cause the structure to move unless required by e.g. the redstone power status of the power block.

May not apply to all structure types.
    </td>
  </tr>

  <tr>
    <td>
<code>/AnimatedArchitecture specify ...</code>
    </td>
    <td><b>
animatedarchitecture.user.base
    </b></td>
    <td>
Currently not functional :(
    </td>
  </tr>

  <tr>
    <td>
<code>/AnimatedArchitecture stopstructures</code>
    </td>
    <td><b>
animatedarchitecture.admin.stopstructures
    </b></td>
    <td>
Aborts all structure movement tasks.
    </td>
  </tr>

  <tr>
    <td>
<code>/AnimatedArchitecture toggle &lt;structure&gt;</code>
    </td>
    <td><b>
animatedarchitecture.user.toggle<br>
animatedarchitecture.admin.bypass.attribute.toggle
    </b></td>
    <td>
Toggles a structure. If the structure is currently open, it will close. If it is currently closed, it will open.

For types that are intended to move perpetually, this will cause the structure to move for a limited amount of time, 
allowing you to see the structure in motion.
    </td>
  </tr>

  <tr>
    <td>
<code>/AnimatedArchitecture preview &lt;structure&gt;</code>
    </td>
    <td><b>
animatedarchitecture.user.toggle<br>
animatedarchitecture.admin.bypass.attribute.toggle
    </b></td>
    <td>
Shows a preview of a structure. This will cause the structure to move for a limited amount of time as ghost blocks 
using the structure's current settings, allowing you to see the structure in motion without actually moving it.
    </td>
  </tr>

  <tr>
    <td>
<code>/AnimatedArchitecture version</code>
    </td>
    <td><b>
animatedarchitecture.admin.version
    </b></td>
    <td>
Displays the version of the plugin.
    </td>
  </tr>

  <tr>
    <td>
-
    </td>
    <td><b>
animatedarchitecture.admin.bypass.protectionhooks
    </b></td>
    <td>
Allows a user to bypass all protection hooks for plugins such as WorldGuard, PlotSquared, etc,. when creating/toggling 
structures.
    </td>
  </tr>
</table>
