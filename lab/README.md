<h1>
  <span class="headline">Intro to the CLI</span>
  <span class="subhead">Lab</span>
</h1>

## DMV Directory Navigation Lab

In this lab, you'll practice CLI commands by managing a DMV (Dc, Maryland, Virginia) directory structure. You'll create directories and files, navigate between them, and practice moving and copying files.

### Setup

1. Open your terminal.
2. Navigate to the `labs` directory.
3. Create a new directory called `unit-1-intro-to-the-cli-lab`.
4. Run the following command to create the `dmv` directory:
```bash
mkdir dmv
```

### Task 1: Create the DMV Structure (30 minutes)

Inside the `dmv` directory, create the following directory structure exactly as shown:

```
dmv/
├── dc
│   ├── barack.html
│   ├── columbia_heights
│   │   └── rachel.html
│   ├── georgetown
│   │   └── chad.html
│   └── national_mall
│       └── memorials
│           ├── lincoln.html
│           ├── mlk_jr.html
│           └── vietnam.html
├── maryland
│   ├── bethesda
│   │   └── arielle.html
│   └── temple_hills
│       └── skating_center
│           └── paul.html
└── virginia
    ├── arlington
    │   ├── adam.html
    │   └── rosslyn
    │       └── nadia.html
    └── crystal_city
        └── techshop.html
```

Hint: Use `mkdir -p` to create nested directories efficiently!

### Task 2: File Operations (15 minutes)

1. Copy Operations:
   - Copy `lincoln.html` to bethesda directory

2. Move Operations:
   - Move `adam.html` to columbia_heights
   - Rename `barack.html` to `president.html`



### Submission

- run `tree` to show your final directory structure. Take a screenshot and upload the screenshot to the lab submission.


