# Loops in Bash
## `break`, `continue`, `shift`, and redirect output :
### `break` in loops :
The `break` statement immediately terminates the loop, even if the loop condition is still true.
- `break 2` : break the second loop (parent loop) from child loop, similarly `berak 3` and so on.
```bash
for i in 1 2 3 4 5
do
    if [ $i -eq 3 ]; then
        break
    fi
    echo $i
done
echo "Loop ended"
# Output :
# 1
# 2
# Loop ended
```
- Example `break 2` :
```bash
for i in 1 2 3
do
    for j in 1 2 3
    do
        if [ $j -eq 2 ]; then
            break 2
        fi
        echo "$i $j"
    done
done
```
### `continue` in loops :
The `continue` statement skips current iteration (from the place it encountered) and starts the next iteration.
- `continue 2` : skip the current iteration of parent loop while encountered form chile loop, similarly `continue 3` and so no.
```bash
for i in 1 2 3 4
do
    if [ $i -eq 3 ]; then
        continue
    fi

    echo $i
done
echo "Loop ended"
# Output
# 1
# 2
# 4
# Loop ended
```
###  `shift` in bash :
The `shift` command is used to shift positional parameters (command-line arguments) to the left.
- Syntax :
```bash
shift [n]
# shift – Shifts arguments by one position
# shift 2 – Shifts arguments by two positions
# shift n – Shifts arguments by nth positions
```
- Usefull when number of arguments are not known
```bash
# Example 1
#!/bin/bash
while [ $# -gt 0 ]
do
    echo "Argument: $1"
    shift
done
# Example 2
i=1
while [ -n "$1" ]
do
    echo argument $i is $1
    shift
    (( i++ ))
done
```
- After `shift` left most (first argument) is lost.

### Redirecting input and output of loops :
In Bash, we can redirect the input and output of an entire loop, This means:
- `<` : We can take input from a file instead of the keyboard.
- `>` OR `>>` : We can send loop output to a file instead of the terminal.
1. Redirecting input of a loop :
```bash
while IFS= read -r line # A safer way to read lines, preserving whitespace and backslashes
do
    commands
done < input.txt
```
2. Redirecting output of a loop :
- `>` : Use to redirect the output of a loop into a file, this `>` overwrite the existing content of a file.
```bash
for item in List
do
    echo "$item"
done > output.txt 
# output.txt file contain the output of loop only.
```
- `>>` : Use to redirect the output of a loop into a file while appending, this append the content to existing file at last.
```bash
for item in List
do
    echo "$item"
done >> output.txt
```
3. Redirecting both input and output of a loop :
- Both input and output can be redirected
```bash
while IFS= read -r line
do
    commands
done < input.txt > output.txt
```
- `stderr` : can be redirected 
```bash
while IFS= read -r line
do
    commands
done < input.txt 2> output.txt 
# OR 
while IFS= read -r line
do
    commands
done < input.txt > output.txt 2>&1
```

## for do loop :
Commands are executed once for each item in the list.
- Syntax :
```bash
for var in list
do
commands
done
```
### Loop over a List :
```bash
for item in one two "3 joint" fourth
do
    echo $item
done 
# OR
for file in file_make{01..10}
do
    echo $file
done
# NOTE
start=1
end=5
for i in {$start..$end} # not work
do
    command
done
# Important: Brace expansion is performed by Bash before variable expansion. Therefore, this does not work as a dynamic range:
```
- If we omit the `in` list, Bash uses the positional parameters (`"$@"`).
```bash
for arg
do
    echo "$arg"
done
# This is equivalent to
for arg in "$@" # all positional arguments
do
    echo "$arg"
done
```
### C-style for loop :
Syntax :
```bash
for (( initialization(s); condition; updation(s) ))
do
    commands
done
```
- We can also do multiple initializations and updations, but there is usually one condition, while we can use `&&` (logical AND) and `||` (logical OR).
- We can omit any of the three expressions (initialization, condition, updation), If condition is empty then loops infinitely unless we exit it using `break` or another control mechanism.
```bash
for (( i=0; i<=10; i+=2 )); do echo "$i"; done

for (( i=0, j=15; i<=10 || j>=10; i++, j--))
do
    commands
done
```
### Looping through Arrays :
Syntax :
```bash
# FOR Indexed arrays
for item in "${array_name[@]}" # It expands each array element as a separate word, preserving spaces inside elements.
do
    commands
done
# FOR Associative arrays
for index in "${!array_name[@]}" # gives indices of array
do
    commands
done
# OR
for item in "${array_name[@]}" # directly gives all element
do
    commands
done
```
### Using `IFS` with a for loop :
`IFS` stands for **Internal Field Separator**. It controls how Bash splits unquoted expansions into words, The default value includes (Space, Tab, Newline).
- Split a comma-separated string
```bash
data="apple,mango,orange,banana"
IFS=','
for item in $data
do
    echo "$item"
done
```
- Use a subshell to keep the change local
    - The changed `IFS` does not affect the parent shell.
```bash
data="apple,mango,orange"
(
    IFS=','
    for item in $data
    do
        echo "$item"
    done
)
```
### Looping through command output :
We can use command substitution to generate the list for a for loop.
- Syntax :
```bash
for item in $(command)
do
    commands
done
# Example
for file in $(ls)
do
    echo "$file"
done
```
- Warning: This approach is unsafe for filenames containing spaces, tabs, or newlines. For example, a file named `my report.txt`.

### Looping through Files & Directory using glob patterns :
Using bash wildcards
```bash
for file in *.txt *.pdf *.jpg # OR a single file extensions
do
    echo "$file"
done
```
- By default, `*` does not match hidden files (names beginning with `.`), Enable dotglob using `shopt -s dotglob`.
```bash
shopt -s dotglob

for file in /usr/bin/*
do
    echo "$file"
done
```
### Read stdin using `read` OR `mapfile` :
- `read -a` splits the input according to `IFS` and stores the resulting words in an indexed array.
- Using a custom delimiter with `read`:
```bash
IFS=',' read -r -a fruits <<< "apple,mango,orange" # <<<, this tells is a here-string.

for fruit in "${fruits[@]}"
do
    echo "$fruit"
done
```
- For a file containing one item per line, you can load its lines into an array using `mapfile` (also called `readarray`).
```bash
mapfile -t names < names.txt # without < (arrow) reads from stdin
# name is indexed array
for name in "${names[@]}"
do
    echo "$name"
done
```
- Process substitution makes command output available through a file-like path.
    - Syntax : creates a file-like input source from the command's output.
     ```bash
     <(command)
     ```
    - Example :
    ```bash
    mapfile -t files < <(find . -maxdepth 1 -type f)

    for file in "${files[@]}"
    do
        echo "$file"
    done
    ```

### Quick look
| Technique | Syntax |
| --- | --- |
| Basic list | `for x in a b c` |
| No explicit list | `for x (uses "$@")` |
| Brace expansion | `for x in {1..10}` |
| Brace expansion with step | `for x in {1..10..2}` |
| Reverse sequence | `for x in {10..1}` |
| Character sequence | `for x in {a..z}` |
| C-style loop | `for ((i=0; i<10; i++))` |
| Array values | `for x in "${arr[@]}"` |
| Array indexes | `for i in "${!arr[@]}"` |
| Positional arguments | `for x in "$@"` |
| Custom delimiter with IFS | `IFS=','; for x in $data` |
| Command substitution | `for x in $(command)` |
| File globbing | `for f in *.txt` |
| Directory globbing | `for d in */` |
| Associative array keys | `for k in "${!arr[@]}"` |
| Associative array values | `for v in "${arr[@]}"` |
| Infinite loop | `for (( ; ; ))` |
| Multiple variables | `for ((i=0,j=10; i<5; i++,j--))` |
| Nested loop | `A for loop inside another for loop` |
| Early termination | `break` |
| Skip iteration | `continue` |
| Break multiple levels | `break 2` |
| Continue multiple levels | `continue 2` |
---
## while do loop :
Commands are executed only if condition returns `true`.
- Syntax :
```bash
while condition
do
commands
done
```
### Using different conditional expressions :
We can use `[[ ]]`, `[ ]`, or arithmetic evaluation `(( ))` in a while loop, with apporate use of OR(`||`), AND(`&&`) and NOT(`!`).
```bash
i=1
while (( i <= 10 && i % 2 == 0 ))
do
    echo "$i"
    ((i++))
done
```

### Reading a file line by line using `while` :
This is one of the most important uses of a Bash while loop.
```bash
while IFS= read -r line
do
    echo "$line"
done < names.txt
```
- Understand the options :
    - `read` : Reads one line of input
    - `IFS=` : Prevents trimming leading/trailing IFS whitespace
    - `-r` : Prevents backslash interpretation
    - `line` : Variable in which the line is stored
    - `< names.txt` : Redirects the file into the loop
- File with coustom delimiter :
```bash
# Suppose a csv file with (student_id, student_name, student_class)
while IFS=',' read -r id name class
do
    echo "ID: $id with NAME: $name has CLASS: $class"
done < data.csv
```
- Note : It creates problem if Quoted CSV fields containing commas like (1002,"Rahul,Kumar",10)
---
- A common problem occurs when the last line of a file does not end with a newline character.
```bash
while IFS= read -r line || [[ -n "$line" ]] # allows the final nonempty line to be processed anyway.
do
    echo "$line"
done < file.txt
```
### Using `while` with command output :
We can process command output using process substitution with syntax: `<( command )`.
```bash
# Syntax
while IFS= read -r line
do
    echo "$line"
done < <(ls -l)
# OR
count=0
while IFS= read -r line
do
    ((count++))
done < <(cat names.txt)
echo "$count"
```
### Using `while` with **heredoc** :
```bash
while IFS=',' read -r name age city
do
    echo "$name is $age years old and lives in $city"
done <<- EOF
    Rahul,25,Jaipur
    Amit,30,Delhi
    Priya,28,Mumbai
EOF
# OR using here-string (<<<)
data="apple mango orange"
while IFS= read -r line
do
    echo "$line"
done <<< "$data"
```
### Use **`getopts`** with `while` loop :
`getopts` is a built-in Bash command used to parse command-line options, Many Bash script uses `getopts` to read command-line options (flags) and their arguments.
#### Understanding the need :
The main purpose is to accept commands like:
```bash
# Suppose a script named script.sh
./script.sh -a -b hello -c world
```
- It allows us to take acations on the base of passed flages or arguments.
- Help checking valid options and either they are with there required agruments or not.
#### Basic syntax :
```bash
while getopts "options" variable
do
    case "$variable" in
        option1)
            # Commands for option1
            ;;
        option2)
            # Commands for option2
            ;;
        *)
            # Handle invalid options
            ;;
    esac
done
```
| Part | Purpose |
| --- | --- |
| `"options"` | Defines allowed options |
| `:` | Indicates that an option requires an argument |
| `OPTARG` | Stores the option's argument |
| `OPTIND` | Tracks the next argument to process (internal variable) |

```bash
# Example
while getopts "ab:cd:e" opt # Default error handling
do
    case "$opt" in
        a) echo "Option A" ;;
        b) echo "Option B: $OPTARG" ;;
        c) echo "Option C" ;;
        d) echo "Option D: $OPTARG" ;;
        e) echo "Option E" ;;
        *) echo "Invalid option" ;;
    esac
done
```
- Understand :
    - `a` : `-a` takes no argument.
    - `b:` : `-b` requires an argument.
    - `c` : `-c` takes no argument.
    - `d` : `-d` requires an argument.
    - `e` : `-e` takes no argument.
    - `*` : while `getopts` handles error messages by default, using `*` we can print extra message.
```bash
gphani@icme:~$ ./script.sh -abcde
Option A
Option B: cde
gphani@icme:~$ ./script.sh -aceb b_hello -d d_hello
Option A
Option C
Option E
Option B: b_hello
Option D: d_hello
gphani@icme:~$ ./script.sh -ak -d d_hello -b
Option A
./script.sh: illegal option -- k
Invalid option
Option D: d_hello
./script.sh: option requires an argument -- b
Invalid option
```
- If we use leading colon `:` in options (like ->`:ab:c:`) : It means `getopts` won't print its default error messages. Instead, it lets us handle errors using the case statement with two special cases:

| Case | Meaning |
| --- | --- |
| `:` | An option requiring an argument was given without one |
| `\?` | An invalid option was provided |
```bash
# Example 
while getopts ":ab:cd:e" opt # Error handeling on us
do
    case "$opt" in
        a) echo "Option A" ;;
        b) echo "Option B: $OPTARG" ;;
        c) echo "Option C" ;;
        d) echo "Option D: $OPTARG" ;;
        e) echo "Option E" ;;
        :) echo "Option -$OPTARG requires an argument" ;;
        \?) echo "Invalid option: -$OPTARG" ;;
    esac
done
```
- We can't check for multi-character options like `-help`, `getopts` interprets this as multiple single-character options: `-h`, `-e`, `-l`, and `-p` (assuming they are defined).
```bash
gphani@icme:~$ ./script.sh -abcde
Option A
Option B: cde
gphani@icme:~$ ./script.sh -aceb b_hello -d "d hello check"
Option A
Option C
Option E
Option B: b_hello
Option D: d hello check
gphani@icme:~$ ./script.sh -ak -d d_hello
Option A
Invalid option: -k
Option D: d_hello
```




### Quick look
| Technique | Example |
|---|---|
| Basic loop | `while [[ condition ]]` |
| Arithmetic condition | `while (( i <= 10 ))` |
| Test command | `while [ "$i" -le 10 ]` |
| Multiple conditions | `while [[ a && b ]]` OR `while (( a \|\| b ))` |
| Infinite loop | `while true` |
| Null command loop (Infinite) | `while :` |
| Empty condition (Infinite) | `while` |
| Read file | `while IFS= read -r line; do commands; done < file` |
| Read final line without newline | `while IFS= read -r line \|\| [[ -n $line ]]` |
| Custom delimiter with multivariable | `while IFS=',' read -r a b` |
| Read command output | `while read -r line; done < <(command)` |
| Read pipe output | `command \| while read -r line` |
| Here-string single line | `while read -r line; done <<< "$data"` |
| Heredoc | `while read -r line; done << EOF` |
| Read user input | `while read -r input` |
| Check file existence | `while [[ ! -f file ]]` |
| Check process | `while pgrep process` |
| Array iteration | `while (( i < ${#arr[@]} ))` |
| Nested loops | `while condition; do while condition; do ...` |
| Break | `break` |
| Continue | `continue` |
| Break multiple levels | `break 2` |
| Continue multiple levels | `continue 2` |

---
## until do loop :
Commands are executed only if condition returns `false`, opposite of while loop.
```bash
until condition
do
    commands
done
```
---
## select loop :
The `select` loop commonly used in shell scripts to create interactive menus that allows users to choose an option from a numbered list.
- Syntax :
```bash
select variable in List
do
    commands
done
```
- `variable` : Stores the selected item from the list.
- `PS3` : By default, Bash displays `#?` as the prompt, we can changes the default menu prompt with variable `PS3`.
```bash
#!/bin/bash
PS3="ENTER THE OPTION NUMBER: "
select fruit in Apple Mango Banana Exit
do
    echo "You selected: $fruit"
    if [ "$fruit" = "Exit" ]; then
        break
    fi
done
```
- Output :
```bash
# with default PS3
gphani@icme:~$ cat script.sh
#!/bin/bash
select fruit in Apple Mango Banana Exit
do
    echo "You selected: $fruit"
    if [ "$fruit" = "Exit" ]; then
        break
    fi
done
gphani@icme:~$ ./script.sh
1) Apple
2) Mango
3) Banana
4) Exit
#? 1
You selected: Apple
#? 2
You selected: Mango
#? 3
You selected: Apple
#? 4
You selected: Exit
# with custom PS3
gphani@icme:~$ cat script.sh
#!/bin/bash
PS3="ENTER THE OPTION NUMBER: "
select fruit in Apple Mango Banana Exit
do
    echo "You selected: $fruit"
    if [ "$fruit" = "Exit" ]; then
        break
    fi
done
gphani@icme:~$ ./script.sh
1) Apple
2) Mango
3) Banana
4) Exit
ENTER THE OPTION NUMBER: 1
You selected: Apple
ENTER THE OPTION NUMBER: 2
You selected: Mango
ENTER THE OPTION NUMBER: 3
You selected: Banana
ENTER THE OPTION NUMBER: 4
You selected: Exit
```
---
# Shell Arithmetic
## Shell arithmetic with built-in bash commands & features
Shell arithmetic allows us to perform calculations using integers and variables directly in Bash scripts, using built-in commands & features.

1. Using `$((  ))`:

2. Using `let` : It is a built-in Bash command used to perform arithmetic calculations and assign the result to a variable.
- Syntax:
```bash
let expression
```
- Inside `let`, we can use variable names directly (i.e. need not to use with `$num`, simplly `num` works)
```bash
let a=5+10 # whole expression is passed to let command & result is saved in a
let "a = 5 + 10" # we spaces is given then it should be quoted 
# Because without quotes, spaces separate shell arguments. Quoting keeps the complete arithmetic expression together as one argument to let.
num=10
let a=$1+num # num is variable while $1 is argument passed with script, variable can be used without $variable
```
- **Remember:** let is useful, but for modern Bash scripts, $((...)) is generally easier to read.

3. Using `expr`: Unlike `let`, `expr` is a command that prints the result to standard output, and is another way to perform arithmetic in shell scripting.
- Syntax:
```bash
expr number operator number
```
- Must put space between the numbers and the operator. Because expr treats its arguments separately. It expects the numbers and operator as individual arguments (i.e. Incorrect: `expr 10+20`, Correct: `expr 10 + 20`).
- **`expr` command operators**:

| Expressions | Meaning |
| --- | --- |
| `a + b` | Return arithmetic sum of a and b |
| `a - b` | Return arithmetic difference of a and b |
| `a \* b` | Return arithmetic product of a and b |
| `a / b` | Return arithmetic quotient of a divided by b |
| `a % b` | Return arithmetic remainder of a divided by b |
| `a \> b` | Return 1 if a greater than b; else return 0 |
| `a >= b` | Return 1 if a greater than or equal to b; else return 0 |
| `a \< b` | Return 1 if a less than b; else return 0 |
| `a <= b` | Return 1 if a less than or equal to b; else return 0 |
| `a = b` | Return 1 if a equals b; else return 0 |
| `a \\| b` | Return a if neither argument is null or 0; else return b |
| `a \& b` | Return a if neither argument is null or 0; else return 0 |
| `a != b` | Return 1 if a is not equal to b; else return 0 |
| `str : reg` | Return the position upto anchored pattern match with BRE str |
| `match str reg` | Return the pattern match if reg matches pattern in str |
| `substr str n m` | Return the substring m chars in length starting at position n |
| `index str chars` | Return position in str where any one of chars is found; else return 0 |
| `length str` | Return numeric length of string str |
| `+ token` | Interpret token as string even if its a keyword |
| `\(exprn\)` | Return the value of expression exprn |
- Note : those with `\` need to be escape or passed as literal using single quotes (like `'*'`, `'>'`, `'<'`, `'|'`, `'&'`, `'('`, `')'`) passes that exact string as a literal argument to `expr`, just like escaping with a backslash (`\*`, `\>`, `\<`, `\|`, `\&`, `\(`, `\)`).
- But if we want to store the answer in another variable?, we use command substitution.
```bash
b=$(expr "$a" + 20) # $(  ) runs a command in subshell
```

4. Usinng `$[ expression ]` : `$[ ... ]` is an old Bash arithmetic syntax and is deprecated. we may encounter it in older scripts, but you should use `$(( ... ))` in new scripts.
- Syntax:
```bash
a=10
b=$[ a + 5 ]
echo "$b" # Output: 15
```

5. **Using `$(( expression ))`** : This is the most important & frequently used arithmetic expansion.
- Syntax:
```bash
$(( expression ))
variable=$(( expression ))
```
| Operators | Example | Meaning |
| :--- | :--- | :--- |
| `id++` `id--` | `x=5; echo $(( x++ ))` | Post-increment, post-decrement on variable `id` |
| `++id` `--id` | `x=5; echo $(( ++x ))` | Pre-increment, pre-decrement on variable `id` |
| `+` `-` (unary) | `x=-5; echo $(( -x ))` | Unary plus, unary minus |
| `~` `!` | `echo $(( ~5 ))`, `echo $(( !0 ))` | Bitwise NOT, logical NOT |
| `**` | `echo $(( 2 ** 3 ))` | Exponentiation |
| `*` `/` `%` | `echo $(( 7 * 2 ))`, `echo $(( 7 / 2 ))`, `echo $(( 7 % 2 ))` | Multiplication, integer division, remainder (modulo) |
| `+` `-` (binary) | `echo $(( 10 + 4 ))`, `echo $(( 10 - 4 ))` | Addition, subtraction |
| `<<` `>>` | `echo $(( 3 << 2 ))`, `echo $(( 16 >> 2 ))` | Bitwise left shift, bitwise right shift |
| `<=` `>=` `<` `>` | `echo $(( 5 <= 5 ))`, `echo $(( 5 > 8 ))` | Less than or equal, greater than or equal, less than, greater than |
| `==` `!=` | `echo $(( 5 == 5 ))`, `echo $(( 5 != 5 ))` | Equal to, not equal to |
| `&` | `echo $(( 6 & 3 ))` | Bitwise AND |
| `^` | `echo $(( 6 ^ 3 ))` | Bitwise XOR |
| `\|` | `echo $(( 6 \| 3 ))` | Bitwise OR |
| `&&` | `echo $(( 1 && 0 ))` | Logical AND |
| `\|\|` | `echo $(( 0 \|\| 5 ))` | Logical OR |
| `expr ? true_expr : false_expr` | `x=10; echo $(( x > 5 ? 100 : 200 ))` | Ternary conditional operator |
| `=` `*=` `/=` `%=` `+=` `-=` `<<=` `>>=` `&=` `^=` `\|=` | `x=4; echo $(( x += 6 ))` | Simple and compound assignment |
| `,` | `echo $(( a=2, b=3, a+b ))` | Comma operator |

- Variable names can bw written normally without $.
- Also, script arguments (`$1`, `$2`, etc.) can also be used directly inside `$(( ... ))`.
    - Make sure arguments used are of numeric type.
    - Operations such as (`$1++`, `++$1`) are invalid.

6. Using `(( expression ))` : 
They look almost identical, but they have different purposes.
- `$((...))` is arithmetic expansion. It calculates a value and substitutes that value into your command.
- `((...))` is an arithmetic command. It evaluates an arithmetic expression directly.
    - It is especially useful when you want to update variables.
```bash
#!/bin/bash
count=1
while (( count <= 5 ))
do
    echo "$count"
    (( count++ ))
done
```

- **NOTE :** Bash supports integer arithmetic directly. It does not normally handle decimal calculations accurately using its built-in arithmetic.

## **Using Bash Calculator `bc`** :
In Bash, `bc`(Basic Calculator) is an arbitrary‑precision command‑line calculator and mini‑language used to perform mathematical operations—including floating‑point arithmetic—that Bash cannot handle natively. 
- It supports operators, variables, functions, and can run interactively or via piped input.
- If directly run `bc` in bash it open Basic calculator in CLI mode, excape using Ctrl+z.
```bash
# Basic Syntax
echo "expression" | bc # Returns the result of expression
# Example
echo "10 + 5" | bc # Output : 15
```
- To calculate decimal values, use `scale` to specify number of decimal points.
```bash
a=10
b=20
echo "scale=2; ($a + $b) / 2" | bc # Output : 15.00
```
- Or using, `bc -l` which loads the standard mathematical library and sets the default scale to 20 decimal places.
```bash
echo "sqrt(25)" | bc -l # Output : 5.00000000000000000000
```
- Supports various operations:
1. Arithmetic operators :

    | Operator | Example | Meaning |
    |---|---|---|
    | `+` | `echo "10 + 5" \| bc` | Addition |
    | `-` | `echo "10 - 5" \| bc` | Subtraction |
    | `*` | `echo "10 * 5" \| bc` | Multiplication |
    | `/` | `echo "10 / 5" \| bc` | Division |
    | `%` | `echo "10 % 3" \| bc` | Modulus (remainder) |
    | `^` | `echo "2 ^ 3" \| bc` | Exponentiation (power) |

2. Comparison Operators :

    | Operator | Example | Meaning |
    |---|---|---|
    | `<` | `echo "5 < 10" \| bc` | Less than |
    | `>` | `echo "10 > 5" \| bc` | Greater than |
    | `<=` | `echo "5 <= 10" \| bc` | Less than or equal to |
    | `>=` | `echo "10 >= 5" \| bc` | Greater than or equal to |
    | `==` | `echo "5 == 5" \| bc` | Equal to |
    | `!=` | `echo "5 != 10" \| bc` | Not equal to |

3. Logical Operators :

    | Operator | Example | Meaning |
    |---|---|---|
    | `!` | `echo "!0" \| bc` | Logical NOT |
    | `&&` | `echo "1 && 1" \| bc` | Logical AND |
    | `||` | `echo "1 || 0" \| bc` | Logical OR |

4. Assignment Operators :

    | Operator | Example | Meaning |
    |---|---|---|
    | `=` | `a=10` | Assign value |
    | `+=` | `a+=5` | Add and assign |
    | `-=` | `a-=5` | Subtract and assign |
    | `*=` | `a*=5` | Multiply and assign |
    | `/=` | `a/=5` | Divide and assign |
    | `%=` | `a%=3` | Modulus and assign |
    | `^=` | `a^=2` | Power and assign |

5. Mathematical Functions (bc -l) :

    | Function | Example | Meaning |
    |---|---|---|
    | `sqrt(x)` | `sqrt(25)` | Square root |
    | `s(x)` | `s(1)` | Sine (radians) |
    | `c(x)` | `c(1)` | Cosine (radians) |
    | `a(x)` | `a(1)` | Arctangent |
    | `l(x)` | `l(10)` | Natural logarithm |
    | `e(x)` | `e(2)` | Exponential function (e^x) |
    | `j(n,x)` | `j(2,1)` | Bessel function of integer order n |

6. Special Features :

    | Feature | Example | Meaning |
    |---|---|---|
    | `scale` | `scale=2; 10/3` | Sets decimal precision for division |
    | `ibase` | `ibase=2; 1010` | Sets input number base |
    | `obase` | `obase=2; 10` | Sets output number base |
    | `length(x)` | `length(12345)` | Number of digits in a number |
    | `scale(x)` | `scale(12.345)` | Number of fractional digits |
    | `read()` | `a=read()` | Reads a value from standard input |

---
# Heredoc feature in Bash
A heredoc (short for here document) lets you pass multiple lines of text or commands as input to another command.
```bash
# Basic Syntax
command <<- MARKER # A hyphen tells bash to *ignore* leading tabs
    line 1
    line 2
    line 3
MARKER
# OR
command << MARKER
line 1
line 2
line 3
MARKER
# OR
command <<< "string"
```
- `<<<` : Here-string; supplies one string as input, followed by a newline
- `<<` : Starts a heredoc; preserves leading tabs and spaces.
- `<<-` : Starts a heredoc; removes leading tabs.
    - Remember :`<<-` removes leading tabs, not ordinary spaces. If you indent the lines using spaces, they will not be removed.
- `MARKER` is a delimiter that tells Bash where the input ends, can be any word: EOF, ABC, END, STOP, etc.
```bash
# Example
a=2.5
b=3.2
c=4

d=$(bc -l << EOF
scale = 5
($a+$b)^$c
EOF
)

echo $d # Output : 1055.6001
```
# Execute commands
exec and eval are two important built-in commands. Both can execute commands, but they work differently.
## `exec` command :
Executes a command by replacing the current shell process, (or modifies file descriptors when used without a command).
- If new program is launched successfully, it will not return control to the shell.
- If new program fails to launch, control back to shell.
1. For launching new program :
- Syntax :
```bash
exec command
```
- Example :
```bash
#!/bin/bash
echo "Start"
exec date
echo "End"
```
- Output :
```bash
Start
Mon Nov 30 ...
```
2. Using `exec` with file descriptors :
```bash
exec 3> output.txt # Opens output.txt for writing using file descriptor 3
echo "Hello" >&3 # 	Sends output to file descriptor 3
echo "Welcome" >&3 # Sends output to file descriptor 3
exec 3>&- # Closes file descriptor 3
echo "This appears on terminal" # display on terminal
```
- `Output.txt` contains :
```bash
Hello
Welcome
```
- `Terminal` display :
```bash
This appears on terminal
```
3. Using `exec` for input/output redirection :
We can also use exec without specifying a command.
```bash
exec > output.txt # changes the redirection for the entire current shell, not just one command.
echo "Hello"
echo "Welcome to Bash"
# OR fro input
exec < input.txt
while read line
do
    echo "$line"
done
```
## `eval` command :
The `eval` command is used to evaluate and execute a command that is constructed dynamically as a string.
- Syntax :
```bash
eval [arguments]
```
- Example :
```bash
#!/bin/bash
echo "Start"
cmd="date"
eval "$cmd"
echo "End"
```
- Output :
```bash
Start
Mon Nov 30 ...
End
```
- `eval` executes `date`, but the current shell continues executing subsequent commands.

# Debugging (`set -x`) :
Debugging in Bash means finding and fixing errors in a shell script when the script does not work as expected.
## Using `-x` option (Execution tracing) :
It displays each command before executing it, along with its expanded arguments.
- `script.sh` :
```bash
#!/bin/bash
a=10
b=20
sum=$((a+b))
echo "Sum is $sum"
```
- Syntax :
```bash
gphani@icme:~$ bash -x script.sh
+ a=10
+ b=20
+ sum=30
+ echo 'Sum is 30'
Sum is 30
```
## Using `-v` option (Verbose mode) :
The `-v` option displays each line of the script as Bash reads it, before processing it.
- It does not show the expanded values
- `script.sh` :
```bash
#!/bin/bash
name="Rahul"
echo "Hello $name"
```
- Syntax :
```bash
gphani@icme:~$ bash -v script.sh
#!/bin/bash
name="Rahul"
echo "Hello $name"
Hello Rahul
```
## Using set `-x` and set `+x` :
Wecan enable and disable debugging from inside a script.
- `set -x` : Enables execution tracing.
- `set +x` : Disables execution tracing.
- `script.sh` :
```bash
#!/bin/bash
echo "Normal execution"
set -x
a=10
b=20
sum=$((a+b))
echo "Sum is $sum"
set +x
echo "Debugging disabled"
```
- Output :
```bash
gphani@icme:~$ ./script.sh
Normal execution
+ a=10
+ b=20
+ sum=30
+ echo 'Sum is 30'
Sum is 30
+ set +x
Debugging disabled
```
## More options :
| Option / Command | Purpose |
| --- | --- |
| `bash -x script.sh` | Execute script with debugging trace |
| `bash -v script.sh` |	Display script lines as read |
| `set -x` | Enable debugging |
| `set +x` | Disable debugging |
| `set -e` | Exit on certain command failures |
| `set -u` | Treat unset variables as  |
| `set -o` | pipefail	Detect failures within pipelines |