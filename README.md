<p align="center">
<img src="https://i.imgur.com/IaocaW1.png" height="40%" width="60%" alt="Linux"/>
</p>

# Linux Exercise: Redirection

In this exercise, I used shell redirection operators to combine file contents, redirect sorted output, append text and command output to existing files, and capture error messages directly from the Linux terminal.

Credit to Colt Steele’s Udemy course, **The Linux Command Line Bootcamp: Beginner to Power User**, for providing both the exercise and the knowledge needed to complete it.
<br />

## Commands, Options, and Operators

### Commands & Options

- `cat` — Displays or combines the contents of files.
- `sort` — Sorts lines of text.
  - `-u` — Sorts lines while excluding duplicate entries.
- `echo` — Displays text passed to it as arguments.
- `date` — Displays the current date and time.

### Redirection Operators

- `<` — Redirects standard input (stdin) from a file.
- `>` — Redirects standard output (stdout) to a file, creating the file if it does not exist or overwriting its existing contents.
- `>>` — Appends standard output (stdout) to a file without overwriting its existing contents.
- `2>>` — Appends standard error (stderr) to a file without overwriting its existing contents.
- `&>>` — Appends both standard output (stdout) and standard error (stderr) to a file without overwriting its existing contents.

## The Exercise

You are taking part in a wildlife survey in a remote portion of the Peruvian Amazon! This morning, three of your research assistants each went on transect walks where they recorded the individual species they observed. Your (simple) job is to combine their findings into a new file that contains all the species that were observed!
1. Create a new file called `all-species.txt` that contains the combined contents of `angela-survey.txt`, `nico-survey.txt`, and `juan-survey.txt`. Do this using a single command!
2. The `all-species.txt` file contains duplicate entries! Use a single command to sort the lines in alphabetical order, only sorting unique entries, and send the output to a new file called `sorted-animals.txt`
3. Now, you go out for a nice morning stroll and stumble upon a large anaconda sunning itself on a log. You should add this observation to the list of species! Start by appending the current date to the end of the `sorted-animals.txt` file using a command (don't open the file manually!). Then append the text "Green Anaconda" to the end of `sorted-animals.txt`
4. Run the non-existent command `ughhh` and redirect any error messages so that they are appended to the `sorted-animals.txt` file.

## What I Did

**1. Create a new file called `all-species.txt` that contains the combined contents of `angela-survey.txt`, `nico-survey.txt`, and `juan-survey.txt`. Do this using a single command!**
<p>
<img src="https://i.imgur.com/jd6jyTm.png" height="100%" width="100%"/>
</p>

I first used `cat` to display the contents of `angela-survey.txt`, `nico-survey.txt`, and `juan-survey.txt` individually so I would have a reference for comparison. I then used `cat angela-survey.txt nico-survey.txt juan-survey.txt > all-species.txt` to combine the contents of all three files and redirect the standard output into a new file called `all-species.txt`. Finally, I used `cat all-species.txt` to verify that the contents of all three original files were successfully included in the new file.

<br />
<br />

**2. The `all-species.txt` file contains duplicate entries! Use a single command to sort the lines in alphabetical order, only sorting unique entries, and send the output to a new file called `sorted-animals.txt`**
<p>
<img src="https://i.imgur.com/t9tfBFr.png" height="100%" width="100%"/>
</p>

I used `sort -u all-species.txt > sorted-animals.txt` to sort the contents of `all-species.txt` alphabetically while excluding duplicate entries. The `-u` option ensures that only unique entries are included in the sorted output, and the `>` redirection operator sends that output to a new file called `sorted-animals.txt`. I then used `cat sorted-animals.txt` to confirm that the entries were sorted alphabetically and that no duplicates remained.

<br />
<br />

**3. Now, you go out for a nice morning stroll and stumble upon a large anaconda sunning itself on a log. You should add this observation to the list of species! Start by appending the current date to the end of the `sorted-animals.txt` file using a command (don't open the file manually!). Then append the text "Green Anaconda" to the end of `sorted-animals.txt`**
<p>
<img src="https://i.imgur.com/KDVqP6n.png" height="100%" width="100%"/>
</p>

I first used `date >> sorted-animals.txt` to append the current date and time to the end of the file, then used `cat` to verify that the information had been added successfully. I then used `echo "Green Anaconda" >> sorted-animals.txt` to append the new species to the file. The `>>` redirection operator allowed me to append the output of both commands without overwriting the existing contents. Finally, I used `cat sorted-animals.txt` again to confirm that both additions were present at the end of the file.

<br />
<br />

**4. Run the non-existent command `ughhh` and redirect any error messages so that they are appended to the `sorted-animals.txt` file.**
<p>
<img src="https://i.imgur.com/myObnPY.png" height="100%" width="100%"/>
</p>

I used `ughhh &>> sorted-animals.txt` to execute a nonexistent command and append its resulting error message to the end of the file. The `&>>` redirection operator appends both standard output (`stdout`) and standard error (`stderr`) without overwriting the existing contents. I then used `cat sorted-animals.txt` to confirm that the error message, `ughhh: command not found`, had been successfully appended to the file. Alternatively, I could have used `2>>` to append only standard error rather than both standard output and standard error.

<br />
<br />

✨ After my last Linux exercise, which I found particularly challenging, this one was a nice change of pace! It was short, sweet, and fun to complete. I really enjoyed learning about redirection operators and discovering how they can be used alongside commands to accomplish even more directly from the Linux terminal.
