# IPC Channels used in this project
[IPC or Inter-process communication channels](https://www.electronjs.org/docs/latest/tutorial/ipc) are used in [electron](https://www.electronjs.org/) for communication among the three processes: main, preload and renderer. 

Some channels used in this project and their possible values are given below.

## pluto-url
Updates the renderer process about the state of Pluto, can have following values:
* 'loading'
* 'updating'
* 'no_update'
* a PlutoURL instance, consisting of url, port and secret.