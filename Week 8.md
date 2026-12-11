# Automating scripts (Using **Cron**)
**Cron** in Linux is a time‑based job scheduler that uses the `crond` daemon and `crontab` files to run commands or scripts automatically at specified times. It checks schedules every minute and executes matching jobs, commonly used for backups, updates, monitoring, and automation.
- Cron works with a background service called the `Cron daemon` (`crond` or `cron`).
    - (In computing, a `daemon` is a program that runs as a background process.)
## `Crontab`
`crontab` stands for Cron Table. It is a file that contains the list of scheduled tasks for a particular user.
- Usefull commands :

| Command | Purpose |
| --- | --- |
| **`crontab -e`** | Edit current user scheduled tasks (most important) |
| `crontab -l` | List current user scheduled tasks |
| `crontab -r` | Remove all current user scheduled tasks |
| `crontab -u username -e` | Edit another user's crontab (with appropriate privileges) |
| `/etc/crontab` | System-wide crontab (not user specific), can't edit using `crontab -e` must edit directly by path `/etc/crontab` |

- There are two commonly used Cron configurations:

1. User crontab : Edit using `crontab -e`, it's a user specific crontab.
```bash
crontab -e # It opens your user's Cron configuration file in an editor.
```
2. System-wide crontab : Can't open using `crontab -e`, to edit directly open `/etc/crontab` and edit it.
```bash
vim /etc/crontab # If root user
sudo vim /etc/crontab # With sudo previllages
```
## Understanding Cron Syntax
- When used with `crontab -e`
```bash
_ _ _ _ _ command
| | | | |
| | | | --> Day of the week (0 - 6)
| | | ----> Month of the year (1 - 12)
| | ------> Day of month (1 - 31)
| --------> Hours (0 - 23)
----------> Minute (0 - 59)
```
- Understanding special characters : Cron provides special characters to make scheduling easier.

| Symbol | Meaning | Examples |
| --- | --- | --- |
| `*` | Every possible value |	`* * * * *` (every minute) |
| `,` | Multiple specific values |	`0 9,18 * * *` (9 AM and 6 PM every day) |
| `-` | Range of values |	`0 9-17 * * *` (every hour from 9 AM to 5 PM, daily) |
| `/` | Step intervals |	`*/5 * * * * ` (every 5 minutes) | 

```bash
5 2 * * 1-5 cd /home/scripts/backup && ./mkbackup.sh
| | | | |
| | | | --> Monday to Friday (1 = Monday, 5 = Friday)
| | | ----> Every month of the year
| | ------> Every day of month
| --------> 2 AM
----------> 5 Minute

# command part
Command --> cd /home/scripts/backup && ./mkbackup.sh
            |                       |       |
            |                       |       --> Run script
            |                       ----------> If directory changes successfully
            ----------------------------------> Change the directory
```

- System-wide crontab : Directly edit the file at `/etc/crontab`.
```bash
_ _ _ _ _ user command
| | | | | |
| | | | | -> Own whose name(user) script have to run
| | | | ---> Day of the week (0 - 6)
| | | -----> Month of the year (1 - 12)
| | -------> Day of month (1 - 31)
| ---------> Hours (0 - 23)
-----------> Minute (0 - 59)

# Example 
5 2 * * 1-5 root cd /home/scripts/backup && ./mkbackup.sh
| | | | |   |
| | | | |   -> AS root user (could be any other user)
| | | | -----> Monday to Friday (1 = Monday, 5 = Friday)
| | | -------> Every month of the year
| | ---------> Every day of month
| -----------> 2 AM
-------------> 5 Minute

# command part
Command --> cd /home/scripts/backup && ./mkbackup.sh
            |                       |       |
            |                       |       --> Run script
            |                       ----------> If directory changes successfully
            ----------------------------------> Change the directory
```

<div style="text-align: left;">
<img src="./images/cron-system-wide.png" alt="System-wide-crontab" width="600" >
</div>

## Other Tools
- The `at` command in Linux is a utility used to schedule commands or scripts to run once at a specific time in the future. Unlike `cron` (which handles recurring tasks), `at` is built for one-off jobs.
- `anacron` is a periodic command scheduler in Linux designed for systems that do not run 24/7 (such as laptops and desktop workstations). Unlike standard `cron`, which skips scheduled tasks if the machine is powered off at the exact scheduled time, `anacron` checks whether a job was missed and runs it once the system boots up or wakes.
- `logrotate` is a Linux system utility that automatically rotates, compresses, removes, and mails log files so they don't fill up your disk. It usually runs daily via a `cron` job or systemd timer, checking rules based on time (daily, weekly, monthly) or file size (size, maxsize).

# `sed` Language
`sed` stands for **Stream Editor**. It is a command-line utility in Linux used to process and manipulate text.
- By default, `sed` does not modify the original file. It prints the modified output to standard output (stdout).
- By default, `sed` process text from standard input (STDIN) if inupt file is not given. 
- **Basic Syntax : (To Run)**
```bash
sed [options] 'command/script' filename

# Direct command
echo story.txt | sed -n '2,3p' # only print 2nd & 3rd lines
# Sed script
sed -f script.sed story.txt # execute from script file
# Or sed -f script.sed < story.txt
```
- Important **options** of sed :

    | Option | Meaning |
    | --- | --- |
    | `-n` | Suppress automatic printing |
    | `-e` | Specify a `sed` command |
    | `-f` | Read commands from a `sed` script file |
    | `-i` | Modify the original file directly |
    | `-E` | Enable extended regular expressions |
    | `-i.bak` | Modify the file and create a .bak backup |
- Note : `sed` automatically prints every line, use `-n` to suppress the auto printing and use `p` with `action` to print explictly.
- Examples :
```bash
sed -i 's/Alice/John/' student.txt # Modifies the original file
sed -E 's/[0-9]+/NUMBER/' student.txt # Uses extended regular expressions.
```

- **Basic Syntax : (Writing Command)**
    - By default, `sed` process one line at a time, and apply actions only on the which matches with address.
```bash
[address] [action] [options]
```

## Pattern space and Hold space
`sed` maintains two important temporary storage areas namely Pattern & Hold space.
1. Pattern space : 
The main working area. Every line read by sed is placed here, and commands operate on this space.

2. Hold space : 
A secondary temporary storage area. We can save text here and retrieve it later.

| Command | Operation |
| --- | --- |
| `h` | Pattern → Hold (overwrite) |
| `H` | Pattern → Hold (append) |
| `g` | Hold → Pattern (overwrite) |
| `G` | Hold → Pattern (append) |
| `x` | Swap Pattern and Hold |

- Hold space becomes useful when:
    - We need to remember an earlier line, want to rearrange lines, want to combine multiple lines, need to perform complex multi-line transformations.
## **Sed statements** 
<div style="text-align: left;">
<img src="./images/sed_statments.png" alt="System-wide-crontab" width="600" >
</div>


## `sed` label
A label defines a location for `b` and `t` commands to jump to.
```bash
# Syntax to create lable
: lable 
# Example
:start
s/error/issue/
```

| Command | Meaning |
| --- | --- |
| `b lable` | Unconditional branching |
| `t lable` | Branch if substitution succeeded |
| `T lable` | Branch if substitution failed |

- Branching (`b`) : The `b` command allows you to jump to a label or the end of the script.
```bash
/error/b skip # - If a line contains error, execution jumps to skip. Otherwise, the substitution is performed.
s/Linux/Ubuntu/
:skip
```
- Test successful substitution (`t`) : The `t` command branches if a substitution has succeeded since the last input line was read or conditional branch was taken.
```bash
s/error/issue/t done # If error is successfully replaced, execution jumps to done, skipping the Linux substitution.
s/Linux/Ubuntu/
:done
```


## `sed` address 
<div style="text-align: left;">
<img src="./images/sed_address.png" alt="System-wide-crontab" width="600" >
</div>

- Addressing determines which lines a command operates on.

| Address |	Meaning |
| --- | --- |
| `n` | nth line |
| `1,5` | Lines 1 to 5 |
| `$` | Last line |
| `%` | Every line |
| `0~2` | Every second line, starting at line 2 (GNU sed) |
| `3,$` | Third line to last |
| `/pattern/command` | Lines containing patterns (`regex`) |
| `/^Linux/` | Lines starting with Linux |
| `/Linux$/` | Lines ending with Linux |
| `/START/,/END/` | Range between matching patterns (`regex`) |
| `!` | Negate the address |

- Regular expression reference: 

| Expression | Meaning |\| Expression | Meaning |
| --- | --- | --- | --- |
| `^` | Beginning of line |\| `[abc]` | Any one of these characters |
| `$` | End of line |\| `[^abc]` | Any character except these |
| `.` | Any single character |\| `[0-9]` | Any digit |
| `*` | Zero or more repetitions |\| `[a-z]` | Lowercase alphabet |
| `+` | One or more (BRE: `\+`) |\| `\{n,m\}` | Repetition range in BRE |
| `?` | Zero or one (BRE: `\?`) |\| `()` | Grouping (BRE: `\(.....\)`) |
| `\|` | Alternation (BRE: `\|`) |\| 
```bash
sed -n -e '2,4p' file.txt # prints lines from 2 to 4 only
sed -n -e '1p' -e '3p' file.txt # OR sed -n '1p;3p' file.txt
sed '/^$/!' file.txt # prints non empty lines only
sed -E '/pattern/command' file.txt # perform commands only on matching lines
sed -n '0~2p' file.txt # print every second line
```

## `sed` action

| Command | Meaning |\| Command | Meaning |
| --- | --- | --- | --- |
| `p` | **Print selected lines** |\| `r file` | Read another file |
| `d` | **Delete selected lines** |\| `w file` | Write selected lines to a file |
| `s/pattern/replacement/flag` | **Substitute using regex match** |\| `n` | Read next line, replacing pattern space |
| `i` | **Insert text before a line** |\| `N` | Append next line to pattern space |
| `a` | **Append text after a line** |\| `: lable` | Define a label |
| `c` | **Replace an entire line** |\| `q` | Quit processing |
| `=` | **Print line number** |\| `b lable` | Unconditional branching |
| `t lable` | Branch if substitution succeeded |\| `T lable` | Branch if substitution failed |

- Suppose a file : `file.txt`
```bash
Linux, I love it
Windows, Use it daily
Ubuntu, Good to learn
Fedora, No words
xyz, Error 
```
- Example :
```bash
sed -n '2,4p' file.txt # Outputs 2 to 4 lines
sed -n -e '1p' -e '3p' file.txt # Outputs only 1 to 3 lines
sed '/^Fe.*/!d' file.txt # Delete every line which do not start with 'Fe', output : Fedora, No words
# Use a different delimiter
sed 's#/home/user#/home/student#' file.txt # No need to escape by '\/'
sed 's/\/home\/user/\/home\/student/' file # normal way
sed '2i macOS' file. # Insert 'macOS' above 2nd line
sed '2a kali Linux' file.txt # Append 'kali linux' below 2nd line
sed '2c Debian' file.txt # Replace entire 2nd line with Debian 
# Read other file
sed '2r extra.txt' file.txt # Reads the contents of extra.txt and inserts them after line 2 of file.txt in the output stream.
# Write file
sed -n '/error/iw errors.txt' file.txt # Writes lines containing error into errors.txt.
```

- Substitution – `s` command :
This is probably the most frequently used feature of `sed`, Syntax :
```bash
sed 's/pattern/replacement/flags' file.txt
```
| Flags | Meaning |
| ---  | --- |
| `s/pattern/replacement/ ` | Replace pattern with first occurence only |
| `s/pattern/replacement/g ` | Replace pattern with all occurence (g stands for global) |
| `s/pattern/replacement/2 ` | Replace pattern with 2nd occurence only |
| `s/pattern/replacement/3g ` | Replace pattern with 2nd occurence and onwards |
| `s/pattern/replacement/i ` | Case-insensitive replacement |
| `s/pattern//g ` | Replace can be left empty |

- Suppose a file : `file.txt`
```bash
54SDFG1DS4 : Login to https://check.org : successfully
54SDFG1DS4 : Login to https://check.org : Active on /check/files/001.html
54SDFG1DS4 : Login to https://check.org : Active on /check/system/check_files
DG15CDS5F9 : Login to https://check.org : successfully
DG15CDS5F8 : Login to https://check.org : Active on /check/files
54SDFG1DS4 : Login to https://check.org : Log off
```
- Examples :
```bash
sed -nE '/.*F8\b/s/"Active"/Current/gp' file.txt # Output : DG15CDS5F8 : Login to https://check.org : Current on /check/files
sed -nE '3s/check/try/gp' file.txt # Output : 54SDFG1DS4 : Login to https://try.org : Active on /try/system/try_files
```




