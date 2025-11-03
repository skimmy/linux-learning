# System Files

Many files in a Linux filesystem have special purposes. Some are used to query information about the system.

## The `/etc` directory

- `/etc/hosts`: contains a list of pairs IP NAME that can be used to assciate (locally) names to addresses
- `/etc/passwd`: contains the list of users, each line has the following form
  ```
  user:password:UID:GID:Comment:home:shell
  ```
  if `passsword` is `x`, it is encrypted and stored in `/etc/shadow`
- `/etc/shadow`: contains encrypted passwords and correlated information. See [this page](https://www.cyberciti.biz/faq/understanding-etcshadow-file/) for more information about shadow file.

## The `/proc` directory

- `/proc/cpuinfo`: Processor information
- `/proc/meminfo`: Memory information
- `/proc/NNN`: Directory containing information about the process with id `NNN`
- `/proc/self`: Directory containing information about the current process
- `/proc/version`: Linux version information

## The `/sys/ directory
- `/sys/devices/`: Contains directories for various devices
