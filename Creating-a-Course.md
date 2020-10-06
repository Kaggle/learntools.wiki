Let's say we're going to create a new course on Kaggle Learn called **Data Science**.

### Notebooks

1. On the command line, navigate to the `learntools/notebooks/` directory.
2. Create a new branch on `master` with a name like `ds-course`. Be sure to check that there isn't already a branch with that name.
3. Decide on a "track name" like `data_science`. This will be the name of the directory where your course files will exist. Check that there isn't already a directory with that name.
4. There should be a Bash script called `new_track.sh`. Run `/.new_track.sh data_science`.
5. Stage the new files: `git add data_science`.
5. Commit the changes: `git commit -m "Create track ds-course."`
6. Create a pull request on GitHub named `[Data Science] New course`.

### Checking Code

1. Navigate to the learntools root directory `learntools/` (the directory containing `setup.py`).
2. Install an editable version of learntools: `pip install --editable .` (note the period).
3. Navigate to `learntools/learntools`.
4. **TODO**