<h1>
  <span class="headline">Intro to the CLI</span>
  <span class="subhead">Manipulating the File System</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to execute CLI commands such as `mkdir`, `touch`, `rm`, and `rmdir` to create, modify, and delete files and directories.

## Creating

Let's create directories and files! We'll get some additional practice navigating the file system too.

### `mkdir`

The `mkdir` command is used to create directories. The `mkdir` command takes a command argument like the `cd` command did. The meaning of that argument is different in this case though. Here, we will specify the path to the directory we want to create. We'll use a relative path again.

Ensure your prompt indicates that you're in the `~` directory. If you're not, run:

```bash
cd ~
```

Now let us go to our Desktop.

```bash
cd Desktop
```

Once you're there, let's try out the `mkdir` command:

```bash
mkdir code
```

Running this command will create a `code` directory! Let's move into that directory with the `cd` command.

This time, only type `cd co` into the command line, then hit the `Tab` key. This should autocomplete the rest of the line, and it should now say `cd code`. Execute that command!

This is called tab completion, and it is the best.

> ♻ **Repeatable pattern:** Tab completion will let you do less typing and save time. It's also more precise than manually typing paths out because it will only complete valid commands and paths. It's also a great tool in VS Code when we start using it.

### Creating Multiple Nested Directories

Want to create several folders at once? The `-p` flag is your friend! It lets you create a whole directory path in one command:

```bash
mkdir -p parent/child/grandchild
```

This is like telling mkdir "create this entire path, even if the parent folders don't exist yet." It's super helpful when you need to create a structured folder setup quickly.

Examples:
```bash
# Create a project structure
mkdir -p my-project/src/components

# Create multiple paths at once
mkdir -p folder1/subfolder folder2/subfolder
```

Think of it like building a family tree - instead of creating each generation one at a time, you can create the whole lineage at once!

### `touch`

You should be in the directory that you just created.

The `touch` command works very similarly to the `mkdir` command, except instead of creating an empty directory, it creates an empty file. Files typically have a file extension like `.html` for HTML files or `.png` for PNG image files.

```bash
touch file.txt
```

The command creates a file with the `.txt` extension, representing a text file.

## Moving and Copying Files

Let's create a practice environment first:

```bash
# Make sure we're in the code directory
pwd
# If not in code directory, go there
cd code

# Create a temp directory for practice
mkdir temp

# Create some files to work with
touch file1.txt file2.txt
touch temp/example.txt

# Let's see what we have
ls
ls temp
```

Now that we have some files to work with, let's see how to move and copy files around!

### `mv` (Move)

The `mv` command is like picking up a file/folder and putting it somewhere else. It can also rename files!

```bash
# Move file1.txt to the temp directory
mv file1.txt temp/

# Rename file2.txt to renamed.txt
mv file2.txt renamed.txt

# Move and rename at the same time
mv renamed.txt temp/newfile.txt
```

Think of `mv` like physically moving a book from one shelf to another, or giving it a new title!

### `cp` (Copy)

The `cp` command creates a copy of a file or directory. It's like making a photocopy!

```bash
# First, create a new test file
touch test.txt

# Copy a file to temp directory
cp test.txt temp/

# Make another copy with a different name
cp test.txt temp/test_backup.txt
```

## Deleting

We may have created more than we need; let's clean up some.

### 🎓 You Do - 15 minutes

Delete the file and the directory that you just created.

- Use the `rm` command to delete the `file.txt` file. The syntax for the `rm` command is similar to the `touch` command, but it destroys instead of creates. There is no trash to recover files from after they are deleted with this command, so use it carefully.
- Navigate out of the current directory so you can delete it. Maybe return to the parent directory like we did earlier?
- Use the `rmdir` command to delete the directory you created in the **You Do** section earlier. This command works similarly to the `mkdir` command but will destroy instead of create like the `rm` command. This command will only delete empty directories.

After you've accomplished those tasks, create the directory structure we'll use for the rest of the course.

In your `Desktop` directory, create a `ga` directory to hold everything you do at General Assembly. Inside of this `ga` directory, make four more directories:

- `labs` - For all lab/homework assignments.
- `lectures` - For all class lectures.
- `projects` - For any large projects done in a course.
- `sandbox` - For quick experimentation.

All lecture material will assume you have this base directory structure, but if you'd like, you may further divide these directories based on topic, week, or any other method you choose.

When you're done, you should be able to run the `ls` command in the `ga` directory and see the following:

![The directory structure for the course!](./assets/course-dir-structure.png)
