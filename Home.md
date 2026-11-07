# TinyBLEFS

Remote file access over BLE for Arduino and Linux. Source, installation and quick start: [GitHub repository](https://github.com/pschatzmann/TinyBLEFS).

## Documentation

| Chapter | Content |
|---|---|
| [Getting started](Getting-started) | Installation, requirements, examples |
| [Client API](Client-API) | [`Mounts`](https://pschatzmann.github.io/TinyBLEFS/classtinyblefs_1_1Mounts.html), [`RemoteFS`](https://pschatzmann.github.io/TinyBLEFS/classtinyblefs_1_1RemoteFS.html), [`RemoteFile`](https://pschatzmann.github.io/TinyBLEFS/classtinyblefs_1_1RemoteFile.html), `copy()` |
| [Server API](Server-API) | [`FileServer`](https://pschatzmann.github.io/TinyBLEFS/classtinyblefs_1_1FileServer.html), file system backends, security |
| [File systems](File-systems) | LittleFS, SPIFFS, FFat, SD, SD_MMC, FatFS, TinyFATFS, Linux: code per platform |
| [Several clients](Several-clients) | `maxSessions`, sessions, keep-alive, limits |
| [Transports](Transports) | BLE adapters, limits, writing your own |
| [Linux tools](Linux-tools) | `tinyblefs` client, `tinyblefs-fuse` (mount as a directory) and `tinyblefs-server` |
| [Logging](Logging) | `TinyBLEFSLogger` |
| [Protocol](Protocol) | Wire format |
| [Test results](Test-results) | What was tested on a PC and on hardware, problems found |
| [Class documentation](https://pschatzmann.github.io/TinyBLEFS/annotated.html) | Doxygen API reference

