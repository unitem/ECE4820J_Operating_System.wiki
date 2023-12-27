
# Introduction to `tmux`
`tmux` in this documentation refers to **terminal multiplexer**, an open-source unix program that allows users to run multiple terminal sessions in a single window.

## Why is `tmux` useful?

1. Remote connection: your process that runs on a remote machine through a normal terminal will be terminated when you loses connection to the server, while `tmux` will ensure a continuous running of the process. In other words, the process and the terminal is separated with `tmux` involved.
2. Multiple terminal windows: `tmux` can also be used to conveniently manage several windows running on the same/different server at the same time, which greatly improves the efficiency of working.

A demo of tmux usage is provided below: 

[![tmux-overview](https://s1.ax1x.com/2022/06/30/juNr3F.png)](https://imgtu.com/i/juNr3F)

## `tmux` hierarchy

> tmux is a client-server implementation. When we start tmux, we are essentially connected to a server instance via a socket connection.

[![tmux-hierarchy](https://s1.ax1x.com/2022/06/30/juNcu9.png)](https://imgtu.com/i/juNcu9)

**server**

- a single server can manage multiple sessions

- the server will terminate when all the associated active sessions are closed


**session**

- a single session can manage multiple windows

**window**

- the guy that occupies the whole space of the associated terminal window
- a single window can manage multiple panes

**pane**

- the minimal active unit in `tmux`
- displayed as a certain rectangle-shaped region in the window
- a single pane corresponds to a single process

**In a nutshell:** 

[![tmux-nutshell](https://s1.ax1x.com/2022/06/30/juNgBR.png)](https://imgtu.com/i/juNgBR)

## Start-up

1. installation

   ```shell
   # Debian/Ubuntu
   $ sudo apt-get install tmux
   
   # Mac
   $ brew install tmux
   
   # Arch/Manjaro
   $ sudo pacman -Syu tmux
   ```
2. open a new tmux session: 

   ```shell
   # tmux [new -s session_name -n window_name]
   tmux new -s test -n w1
   ```
   
   if a session name is not specified, a number (starting from 0) will be assigned.
3. tmux is mostly operated and managed by keyboard shortcuts. specifically, it is achieved through the combination pattern "`prefix` + `keyword`". the `prefix` is `CTRL-B` by default.

## Common commands
you would like to visit this website: [tmux-cheet-sheet](https://tmuxcheatsheet.com/) to save your time. A list of useful commands is provided below:

### terminal usage
list all sessions
```
tmux ls
```
retrieve a session (i.e., bring a tmux session into foreground)
```
tmux at [-t session_name]
```
kill/end a session
```
tmux kill-session -t session_name
```
kill/end all sessions
```
tmux ls | grep : | cut -d. -f1 | awk '{print substr($1, 0, length($1)-1)}' | xargs kill
```

### prefix usage
#### session management
*all of the keys provided below is `keyword`, and they should be used together with the `prefix` (by default `CTRL-B`) as is mentioned in the last section.*
```
:new  open a new session
s     list all sessions
$     rename current session
```
### window management
```
c  create a new window
w  list all windows
n  go to next window
p  go to previous window
f  find a specific window
,  rename current window
&  close current window
```
### adjust window order
```
swap-window -s 3 -t 1  swap window 3 and 1
swap-window -t 1       swap current window and 1
move-window -t 1       move current windo to 1
```
### pane management
```
%  split the current pane vertically
"  split the current pane horizontally
o  swap two panes
x  close the current pane
⍽ (space) change layout
q display the order of all panes with numbers
{ swap with the previous pane
} swap with the next pane
```
### pane size adjustment
```
resize-pane -D          1 pixel downwards
resize-pane -U          1 pixel upwards
resize-pane -L          1 pixel leftwards
resize-pane -R          1 pixel rightwards
resize-pane -D 20       20 pixels downwards
resize-pane -t 2 -L 20  20 pixels rightwards for pane "2"
```
### detach
```
d    detach the current session (NOTE: tmux is still running in the background)
```
### MISC
```
t  display a CLOCK in the middle of the current pane
?  list all shortcuts
:  cmd prompt
```

---
till now, you've already got everything you need to start working with tmux.

## tmux configuration file
tmux also support user-defined config file that can provide you with high efficiency. This part is left as your lab exercise, and a good resource to consult is [this-link](http://www.deanbodenham.com/learn/tmux-conf-file.html)

# Brief intro to `awk`

## Why `awk`?

- many unix command-line produces rows/columns of information

  - example: list all process in the format `pid command`

    ```shell
    ps -ax -o pid,comm 
    ```

- good at string manipulation

- C-style syntax (probably easier??)

- the name `awk` is derived from the language\'s three developers: A. Aho, B. W. Kernighan and P. Weinberger

## Basic structure

- `pattern { action }`

- In an `awk` rule, either the pattern or the action can be omitted, but not both. If the pattern is omitted, then the action is performed for *every* input line. If the action is omitted, the default action is to print all lines that match the pattern.

- `pattern`: when action should be performed. 

  - `BEGIN`/`END`: before any lines are read/after the last line is read

  - can also be regular expression, as we see later.

  - Example:

    ```shell
    BEGIN { print "START" }
          { print         }
    END   { print "STOP"  }
    ```

- dollar signs

  - `$3` means third field. In `awk`, each line is separated into fields using a delimiter, the default delimiter is space.
  - Much like a shell script, where `$3` would mean the third argument
  - Careful! Unlike shell programming, `$` is not evaluated/expanded in quotes. For example, `{ print "$3\t$8" }` would print `"$3    $8"`
  - `$0` means the current line

- **Exercise 1**: create a `csv` file describing files in current directory: 'file' and 'owner'.

  ```shell
  ls -la | awk 'BEGIN { print "file,owner" } { print $7","$3 }' > out.csv
  ```

  Now you can open `out.csv` using pandas or your spreadsheet editor! how nice :)

  (note: i am using `exa` as my `ls`, so you might need select a different field)

- **Exercise 2**: use `ps` to list all processes with `pid` less than 1000 and the command contains the word `systemd`. Include the header information.

  ```shell
  ps -auxef | awk '($2 < 1000 && $11 ~ /systemd/) || NR == 1'
  ```


## Dynamic variables

- It is often the case that `awk` wants to use some shell variables. However, when inside single quotes, the shell variables cannot be expanded. There are many ways to solve the problem and below are two most common methods. As an example, we want to write a shell script `col.sh` that takes one argument, which is the column number that we want to extract.

- **Method 1**:  using `-v`

  ```shell
  #!/bin/bash
  re='^[0-9]+$'
  if ! [[ "$1" =~ $re ]] ; then
  	echo "error: expected number as first argument" >&2
  	exit 1
  fi
  awk -v col="$1" '{ print $col }'
  ```

  Have a try! `ls -la | ./col.sh 1`

  If you are interested, checkout bash regular expressions :)

- **Method 2**: variable after code block

  modify the last line of the above script to:

  ```shell
  awk '{print $col}' col="$1"
  ```

  and have a try!!

## `awk` built-in variables

- `FS`: input field separator, default space. can be specified using `-F`
- `OFS`: output field separator

**example**: create a `csv` from `/etc/passwd` with the fields: user, home, login shell, where the shell is not `nologin`.

```shell
awk 'BEGIN { FS=":"; OFS="," } $7 !~ /nologin/ || NR==1 { print $1,$6,$7 }' /etc/passwd > out.csv
```

- `NF`: number of fields on current line
- `NR`: line number, starting from 1
- `RS`: record separator, default is new line
- `ENVIRON`: access environment variables, example: `ENVIRON["PWD"]`

## `awk` scripting

**example**: transpose an matrix

```shell
#!/bin/awk -f
{
     if (max_nf < NF)
          max_nf = NF
     max_nr = NR
     for (x = 1; x <= NF; x++)
          vector[x, NR] = $x
}

END {
     for (x = 1; x <= max_nf; x++) {
          for (y = 1; y <= max_nr; y++)
               printf("%s ", vector[x, y])
          printf("\n")
     }
}
```

When given the input

```
1 2 3 4 5 6
2 3 4 5 6 1
3 4 5 6 1 2
4 5 6 1 2 3
```

it outputs

```
1 2 3 4 
2 3 4 5 
3 4 5 6 
4 5 6 1 
5 6 1 2 
6 1 2 3
```

#### References

- https://www.grymoire.com/Unix/Awk.html
- https://ipads.se.sjtu.edu.cn/zh/slides/tutorial-2021/Tutorial01_Shell.pdf
- https://www.gnu.org/software/gawk/manual/html_node/index.html#SEC_Contents
- https://www.math.utah.edu/docs/info/gawk_12.html#:~:text=The%20awk%20language%20provides%20one,be%20a%20valid%20array%20name

