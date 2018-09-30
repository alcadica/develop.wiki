To create a simple plugin for develop is easy. 

#### Requirements

* elementary OS 5
* develop ^0.10.0
* elementary-sdk
* meson
* a text editor

#### What is required for plugin creation

Create your plugin directory somewhere (in this case, we name it as `~/workspace/my-develop-plugin`).

Create a meson.build file and copy this code below

```python
pkg = import('pkgconfig')

plugin_name = 'com.github.myname.develop.my-develop-plugin'

plugin_files = files (
    'plugin.vala',
    'handlers.vala'
)

my_plugin = shared_module(
    plugin_name,
    plugin_files,
    dependencies: [
        dependency('libalcadicadevelopplugin'),
        dependency('gio-unix-2.0', version: '>=2.20')
    ],
    install: true,
    # this will tell the compiler to build and copy the library in this folder
    # this is required in order to run your plugin
    install_dir: join_paths ('local', 'share', 'com.github.alcadica.develop', 'plugins')
)
```

Create a file named `plugin.vala` and paste the code below

```vala
/*
* Copyright (c) 2011-2018 me 
*
* This program is free software; you can redistribute it and/or
* modify it under the terms of the GNU General Public
* License as published by the Free Software Foundation; either
* version 2 of the License, or (at your option) any later version.
*
* This program is distributed in the hope that it will be useful,
* but WITHOUT ANY WARRANTY; without even the implied warranty of
* MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the GNU
* General Public License for more details.
*
* You should have received a copy of the GNU General Public
* License along with this program; if not, write to the
* Free Software Foundation, Inc., 51 Franklin Street, Fifth Floor,
* Boston, MA 02110-1301 USA
*
* Authored by: me <me@mail.com>
*/

using Alcadica.Develop.Plugins;

[ModuleInit]
public static Type plugin_init (TypeModule type_module) {
	return typeof (com.myname.develop.myDevelopPlugin);
}

namespace com.myname.develop {
	public class myDevelopPlugin : Plugin {
		public override string get_name () {
			return "com.alcadica.develop.plugins.Treeview";
		}
		
		public override void activate (Entities.PluginContext context) {
			
		}

		public override void deactivate (Entities.PluginContext context) {
			
		}
		
		public override void registered () {
			welcome_log_message ("Hello world");
		}

		public override void unregistered () {
			this.dispose ();
		}
	}
}
```

Inside a terminal, copy and paste this command once:

```bash
meson build --prefix=/usr
```

and then to build write

```bash
sudo ninja -C ./build/ install
```

If you run develop from a terminal, you will read a message with your "Hello world" info.