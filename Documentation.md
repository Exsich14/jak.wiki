# Important aspects
The file must have an entry point `func main() {}`, otherwise the file will not work. Actions can only be inside functions, but declarations can be outside functions. You can also declare comments using `// Comment`. There is a command `raise "Error"` that stops code execution and writes the error that was written in parentheses, meaning that everything after raise can be considered empty space

# Commands
There are actions such as `+ - / *` and verification actions that are used in if, for example `== > < >= <= !=`. There are standard commands such as print, if, else, etc. Here is the code with all the commands that can be used:
```// === Constants ===
#const MAX = 10
#const GREETING = "Hello"
#const FLAG = true

// === Functions ===
func greet(name) {
    print GREETING
    print name
}

func add(a, b) {
    return a + b
}

func checkValue(x) {
    if x > MAX {
        // raise "Value exceeds MAX!"  // <-- this line is disabled by default
    } else if x == 0 {
        print "Value is zero"
    } else {
        print "Value is okay"
    }
}

func main() {
    // Variables
    set a = 5
    set b = 3
    set name = "Alice"
    set flag = false

    print "=== Basic print ==="
    print a
    print b
    print name
    print flag

    print "=== Function call ==="
    greet(name)
    set sum = add(a, b)
    print sum

    print "=== Conditionals ==="
    checkValue(a)
    set x = 8
    checkValue(x)  // no raise will trigger because x <= MAX

    print "=== Updating variables ==="
    set a = 20
    print a

    print "=== Constants ==="
    print MAX
    print GREETING
    print FLAG

    print "=== Raise example ==="
    // Uncomment the next line to test raise stopping execution
    // raise "This is a manual error"

    print "=== Arithmetic examples ==="
    set y = a + b
    set z = y * 2
    print y
    print z

    print "=== Comparisons ==="
    if a > b {
        print "a is greater than b"
    } else if a == b {
        print "a equals b"
    } else {
        print "a is less than b"
    }

    print "=== Boolean example ==="
    if FLAG and not flag {
        print "FLAG is true and flag is false"
    }
}
```

## Actions table

| Operator | Meaning |
|----------|--------|
| `+` `-` `*` `/` | Arithmetic |
| `==` | Equals |
| `!=` | Not equals |
| `>` `<` `>=` `<=` | Comparisons |
| `and`, `or`, `not` | Boolean logic |

## Run

Save the file as name.jak, run the command `jakc name.jak` via the [interpreter](https://github.com/Exsich14/jak/wiki/How-to-make-interpreter-works%3F).