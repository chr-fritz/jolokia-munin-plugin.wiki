At the moment the build will only create a debian package. Other package types are not available. The latest releases are available on the [Github's releases page](https://github.com/chr-fritz/jolokia-munin-plugin/releases).

The installation guide referes to the current snapshot version.

## Installing the debian package
Before you can run the jolokia-munin-plugin you have to install a Java 8 jvm separately. It is currently only tested against the Oracle JDK 8.

Download the latest release from [releases](https://github.com/chr-fritz/jolokia-munin-plugin/releases) and execute the following command as root: ```dpkg -i jmp-deb_VERSION_all.deb```.

This will install the jolokia-munin-plugin with a basic configuration. You have to configure the plugin and also your munin server to see the plugin in munin.

## Configuring the plugin
The plugin supports two different ways of operating.
 - Default munin way: Starts for every request to the plugin a new process
 - Let the plugin operate as a separate munin node

The plugin is configured through some config files (debian package):
- ```etc/default/jolokia-munin-plugin```: Basic operating settings
- ```etc/jolokia-munin-plugin/jolokia.xml``` Configuring the munin-graphs
- ```etc/jolokia-munin-plugin/logback.xml``` Logging settings

### Configuring the plugin using the munin standard way
This way is provided by the default configuration.
First you have to configure the graphs which should be shown by munin. This can be done in ```etc/jolokia-munin-plugin/jolokia.xml```. Please take a look into the [provided example file](https://github.com/chr-fritz/jolokia-munin-plugin/blob/master/jmp-deb/src/deb/etc/jolokia-munin-plugin/jolokia.xml) to see how it works.

After you configured all graphs you have to activate the plugin in munin by creating a link ```/etc/munin/plugins/jolokia``` to ```/usr/share/munin/plugins/jolokia``` and restart the ```munin-node``` service by executing ```service munin-node restart```. After the next munin run you should see your configured graphs in munin.