The behaviour of a number of aspects of MRtrix3 can be controlled by various settings in the configuration file, described here. The full list of configuration options is listed on [full list of configuration options page](List-of-configuration-file-options).

#### Location

MRtrix applications will attempt to read configuration information from a number of possible locations, if they exist. There will in general be a system-wide configuration file, and a user specific configuration file. Their exact location is platform-dependent, as detailed below:

platform | system  | user 
--- | ---- | ----
Unix (including GNU/Linux & MacOSX) | `/etc/mrtrix.conf` | `$HOME/.mrtrix.conf`
Windows	| `C:\mrtrix.conf` | `$HOME\mrtrix.conf`<br> (e.g. C:\Documents and Settings\username\mrtrix.conf)

The system-wide configuration file will be read first (if found), followed by the user configuration file (if found). In case of conflict between the system-wide and user configuration, the user settings will be used. If a particular configuration parameter is not defined, MRtrix will use hard-coded defaults.

#### Format

The configuration files are text files, with each line containing a key: value pair. For example:

```
Analyse.LeftToRight: false
NumberOfThreads: 2
```

*Note:* key names are case-sensitive.

The value entry may be interpreted by MRtrix applications as either:

- Boolean: allowed values here are true or false
- Integer: any integer value
- Floating-point: any floating-point value
- Text: any text string, without any further interpretation
