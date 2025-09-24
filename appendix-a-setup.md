# Appendix A: Installation and Setup Guide

## Getting Started Without Pain

Setting up logic programming environments shouldn't require a PhD. This guide will get you running with minimal fuss. We'll cover the major platforms and common gotchas that waste hours of your life.

## Prolog: SWI-Prolog (Recommended)

SWI-Prolog is the Swiss Army knife of Prologs—batteries included, actively maintained, and works everywhere.

### macOS

```bash
# Homebrew (easiest)
brew install swi-prolog

# MacPorts (alternative)
sudo port install swi-prolog

# Verify installation
swipl --version
```

### Linux

```bash
# Ubuntu/Debian
sudo apt-get update
sudo apt-get install swi-prolog

# Fedora/RHEL
sudo dnf install swipl

# Arch
sudo pacman -S swi-prolog

# From source (latest version)
git clone https://github.com/SWI-Prolog/swipl-devel.git
cd swipl-devel
git submodule update --init
mkdir build
cd build
cmake ..
make
sudo make install
```

### Windows

Download the installer from https://www.swi-prolog.org/Download.html

Or use Chocolatey:
```powershell
choco install swi-prolog
```

### Quick Test

```bash
# Start REPL
swipl

# Test it works
?- write('Hello, Logic!').
Hello, Logic!
true.

?- halt.
```

### Essential SWI-Prolog Packages

```prolog
% In SWI-Prolog REPL
?- pack_install(dcg_utils).     % Better DCG utilities
?- pack_install(func).          % Functional programming
?- pack_install(tap).           % Test framework
?- pack_install(clpfd).         % Usually pre-installed
?- pack_install(reif).          % Reification library
```

### IDE Setup

#### VSCode (Recommended)
```bash
# Install VSCode extension
code --install-extension arthurwang.vsc-prolog
```

Settings.json:
```json
{
    "prolog.executablePath": "/usr/local/bin/swipl",
    "prolog.linter.run": "onType",
    "prolog.linter.delay": 500
}
```

#### Emacs
```elisp
;; Add to .emacs or init.el
(require 'package)
(add-to-list 'package-archives '("melpa" . "https://melpa.org/packages/"))
(package-initialize)

;; Install prolog-mode
(unless (package-installed-p 'prolog)
  (package-refresh-contents)
  (package-install 'prolog))

(setq prolog-system 'swi)
(setq prolog-program-name "/usr/local/bin/swipl")
```

## Mercury

Mercury has a steeper setup curve but rewards you with blazing performance.

### Prerequisites

Mercury needs a C compiler (gcc or clang) and GNU make.

### macOS

```bash
# Install prerequisites
brew install gcc make

# Download Mercury (check for latest version at https://dl.mercurylang.org)
curl -O https://dl.mercurylang.org/release/mercury-srcdist-22.01.8.tar.gz
tar xzf mercury-srcdist-22.01.8.tar.gz
cd mercury-srcdist-22.01.8

# Configure (this takes a while)
./configure --prefix=/usr/local/mercury

# Build (grab coffee, this takes 30+ minutes)
make
sudo make install

# Add to PATH
echo 'export PATH=/usr/local/mercury/bin:$PATH' >> ~/.zshrc
source ~/.zshrc

# Verify
mmc --version
```

### Linux

```bash
# Ubuntu/Debian prerequisites
sudo apt-get install gcc make libhwloc-dev

# Fedora prerequisites
sudo dnf install gcc make hwloc-devel

# Download and build (same as macOS)
wget https://dl.mercurylang.org/release/mercury-srcdist-22.01.8.tar.gz
tar xzf mercury-srcdist-22.01.8.tar.gz
cd mercury-srcdist-22.01.8
./configure
make
sudo make install
```

### Windows

Use WSL2 (Windows Subsystem for Linux) and follow the Linux instructions. Native Windows builds are painful.

### Quick Test

Create `hello.m`:
```mercury
:- module hello.
:- interface.
:- import_module io.

:- pred main(io::di, io::uo) is det.

:- implementation.

main(!IO) :-
    io.write_string("Hello, Mercury!\n", !IO).
```

Compile and run:
```bash
mmc hello.m
./hello
```

### Mercury IDE Support

#### VSCode
```bash
code --install-extension mizchi.vscode-mercury
```

#### Vim
```vim
" Add to .vimrc
Plug 'vim-scripts/mercury.vim'
```

## miniKanren

miniKanren lives inside host languages. Here are the major implementations:

### Scheme (Original)

```bash
# Install Racket
# macOS
brew install racket

# Linux
sudo apt-get install racket  # Ubuntu/Debian
sudo dnf install racket       # Fedora

# Install miniKanren package
raco pkg install minikanren
```

Test file `test.rkt`:
```racket
#lang racket
(require minikanren)

(run* (q)
  (== q 'hello))
; => '(hello)
```

### Clojure (core.logic)

```bash
# Install Leiningen
# macOS
brew install leiningen

# Linux
curl https://raw.githubusercontent.com/technomancy/leiningen/stable/bin/lein > ~/bin/lein
chmod +x ~/bin/lein
```

Create `project.clj`:
```clojure
(defproject logic-test "0.1.0"
  :dependencies [[org.clojure/clojure "1.11.1"]
                 [org.clojure/core.logic "1.0.1"]])
```

Test file `test.clj`:
```clojure
(ns test
  (:require [clojure.core.logic :as l]))

(l/run* [q]
  (l/== q :hello))
; => (:hello)
```

### Python

```bash
pip install kanren

# Or with conda
conda install -c conda-forge python-kanren
```

Test file `test.py`:
```python
from kanren import run, eq, var

x = var()
result = run(1, x, eq(x, 42))
print(result)  # (42,)
```

### JavaScript/Node.js

```bash
npm install logic-js
```

Test file `test.js`:
```javascript
const {run, eq, lvar} = require('logic-js');

const x = lvar('x');
const result = run([x], eq(x, 42));
console.log(result); // [42]
```

### Ruby

```bash
gem install mini_kanren
```

Test file `test.rb`:
```ruby
require 'mini_kanren'

include MiniKanren::Extras

result = run_all{ |q| eq(q, :hello) }
puts result # [:hello]
```

## Environment Configuration

### Prolog Path Setup

```bash
# .bashrc or .zshrc
export PROLOG_HOME=/usr/local/bin/swipl
alias prolog='swipl'
alias pl='swipl -q'  # Quiet mode

# Useful aliases
alias plc='swipl -c'  # Compile mode
alias pld='swipl -g debug'  # Debug mode
alias plt='swipl -g run_tests'  # Test mode
```

### Mercury Path Setup

```bash
# .bashrc or .zshrc
export MERCURY_HOME=/usr/local/mercury
export PATH=$MERCURY_HOME/bin:$PATH
export MANPATH=$MERCURY_HOME/man:$MANPATH

# Useful aliases
alias mc='mmc'
alias mmi='mmc --make-interface'
alias mmo='mmc -O3'  # Optimized compilation
```

## Docker Environments

For consistency across machines:

### SWI-Prolog Docker

```dockerfile
# Dockerfile
FROM swipl:latest

WORKDIR /app
COPY . /app

CMD ["swipl", "main.pl"]
```

```bash
docker build -t my-prolog-app .
docker run -it my-prolog-app
```

### Mercury Docker

```dockerfile
FROM debian:bullseye

RUN apt-get update && apt-get install -y \
    gcc make curl libhwloc-dev

RUN curl -O https://dl.mercurylang.org/release/mercury-srcdist-22.01.8.tar.gz && \
    tar xzf mercury-srcdist-22.01.8.tar.gz && \
    cd mercury-srcdist-22.01.8 && \
    ./configure && make && make install

WORKDIR /app
COPY . /app

CMD ["mmc", "main.m"]
```

## Common Installation Issues

### Issue: "swipl: command not found"

**Solution**: Add SWI-Prolog to PATH
```bash
which swipl  # Find where it's installed
export PATH=/path/to/swipl/bin:$PATH
```

### Issue: Mercury compilation takes forever

**Solution**: Use parallel make
```bash
make -j$(nproc)  # Linux
make -j$(sysctl -n hw.ncpu)  # macOS
```

### Issue: "Can't find -lreadline"

**Solution**: Install readline development package
```bash
# Ubuntu/Debian
sudo apt-get install libreadline-dev

# macOS
brew install readline
```

### Issue: miniKanren "module not found"

**Solution**: Check you're using the right import
```python
# Python - correct
from kanren import run, eq, var

# Clojure - correct
(:require [clojure.core.logic :as l])

# Racket - correct
(require minikanren)
```

## Testing Your Installation

### Prolog Test Suite

Create `test_install.pl`:
```prolog
:- use_module(library(clpfd)).
:- use_module(library(dcg/basics)).

test_basic :-
    member(X, [1,2,3]),
    X = 2.

test_clpfd :-
    X #> 3,
    X #< 10,
    X = 5.

test_dcg :-
    phrase("hello", "hello").

run_tests :-
    test_basic,
    test_clpfd,
    test_dcg,
    write('All tests passed!'), nl.

:- initialization(run_tests).
```

Run: `swipl -g halt test_install.pl`

### Mercury Test Suite

Create `test_install.m`:
```mercury
:- module test_install.
:- interface.
:- import_module io.
:- pred main(io::di, io::uo) is det.

:- implementation.
:- import_module list, string.

main(!IO) :-
    test_list(!IO),
    test_string(!IO),
    io.write_string("All tests passed!\n", !IO).

:- pred test_list(io::di, io::uo) is det.
test_list(!IO) :-
    List = [1, 2, 3],
    length(List, 3),
    io.write_string("List test passed\n", !IO).

:- pred test_string(io::di, io::uo) is det.
test_string(!IO) :-
    append("Hello, ", "Mercury!", Greeting),
    ( if Greeting = "Hello, Mercury!" then
        io.write_string("String test passed\n", !IO)
    else
        io.write_string("String test failed\n", !IO)
    ).
```

Run: `mmc test_install.m && ./test_install`

## Quick Start Templates

### Prolog Project Structure
```
my-prolog-project/
├── src/
│   ├── main.pl
│   └── utils.pl
├── tests/
│   └── test_main.pl
├── README.md
└── Makefile
```

### Mercury Project Structure
```
my-mercury-project/
├── src/
│   ├── main.m
│   └── utils.m
├── tests/
│   └── test_main.m
├── Mercury.options
└── Makefile
```

### Makefile for Prolog
```makefile
.PHONY: run test clean

run:
	swipl -s src/main.pl

test:
	swipl -g run_tests -t halt tests/test_main.pl

clean:
	rm -f **/*.qlf
```

### Makefile for Mercury
```makefile
.PHONY: build run test clean

build:
	mmc --make src/main

run: build
	./src/main

test:
	mmc --make tests/test_main
	./tests/test_main

clean:
	rm -f src/*.mh src/*.err src/main
```

## You're Ready!

With these tools installed, you can run every example in this book. If something doesn't work, check:

1. Is it in your PATH?
2. Do you have the right version?
3. Are prerequisites installed?
4. Did you copy-paste correctly?

When in doubt, the communities are helpful:
- SWI-Prolog: https://swi-prolog.discourse.group/
- Mercury: https://github.com/Mercury-Language/mercury/discussions
- miniKanren: Various host-language communities

Now stop configuring and start coding. The logic awaits.