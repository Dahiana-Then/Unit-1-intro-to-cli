<h1>
  <span class="headline">Intro to the CLI</span>
  <span class="subhead">Tree</span>
</h1>

## What is the tree command?

The tree command is a command-line utility that displays directories and files in a tree-like format. It's like a visual map of your file system, showing you how everything is organized.

### Installing Homebrew and Tree 

Let's install the `tree` command using Homebrew! Follow these steps carefully:

1. First, check if Homebrew is installed:
```bash
brew -v
```

2. If you get an error, install Homebrew:
To install Homebrew, you'll need to run the following command. So just copy and paste it into your terminal and press Enter.
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

> **Note:** When prompted for your password, type it and press Enter. 
> Don't worry if you don't see any characters while typing - this is a security feature!

1. After installation, you'll see some "Next steps" in the output. They'll look something like this:
```bash
==> Next steps:
- In the terminal, it will show you two commands. They look something like this below. 
    (echo; echo 'eval "$(/opt/homebrew/bin/brew shellenv)"') >> ~/.zprofile
    eval "$(/opt/homebrew/bin/brew shellenv)"
```

1. Copy and run BOTH commands shown in your output (they might be different from the example above)

2. Verify Homebrew is working:
You should see a version number when you run the command below.
```bash
brew -v
```

Now, let us install the `tree` command.

1. Install the tree command:
```bash
brew install tree
```

1. Test tree on a given directory:
```bash
tree code
```



