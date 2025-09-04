# Gitflow

If you desire to contribute to the repository, first, you have to create an issue with the related branch. We do **NOT** push on the main branch. Then, in your favorite IDE, select the branch you just created using Github and start committing and pushing. When you are done, submit a pull request and notify one or more reviewers.

## Step 1
<img width="1428" alt="image" src="https://github.com/dothidden/writeups/assets/64088463/2ba98b3a-8182-4f37-a748-4cb4a4af48df">

## Step 2
<img width="1290" alt="image" src="https://github.com/dothidden/writeups/assets/64088463/4046d641-8776-4577-a8df-18d769021503">

## Step 3
Fill in the title with the correct format (FEAT, REFACTOR, BUG, ...), description, labels.
<img width="1316" alt="image" src="https://github.com/dothidden/writeups/assets/64088463/65ae9d20-cb13-4bb3-bc06-7386992afeea">

## Step 4
Create de branch by clicking here
<img width="1280" alt="image" src="https://github.com/dothidden/writeups/assets/64088463/f38e2dcf-2cbf-45f0-a8d7-2d362b0d841f">


## Step 5 
When you are done with your commits you can push it to your new branch and visit Github again
<img width="959" alt="image" src="https://github.com/dothidden/writeups/assets/64088463/dea98311-c3e3-4b25-b8a8-43d085a30418">

## Step 6
Fill in all fields
<img width="959" alt="image" src="https://github.com/dothidden/writeups/assets/64088463/44174ec9-020c-4347-89ce-54059e4bbc0c">

## Step 7

If your pull request is accepted, the issue and the branch will be closed automatically.

# Commit format

Please use [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/) for your commits !

<img width="386" alt="image" src="https://github.com/dothidden/writeups/assets/64088463/9c08c7e8-0af3-4ade-9f40-ca7b63b4142b">

# Adding new CTFs and writeups

To add new CTFs and writeups use the `create.sh` script (only available on Linux). You can type titles with spaces, the script will automatically manage the naming of files and folders.

After completing the changes test the website with the following commands:
```
# test hugo site locally:
hugo server
# might need this sometimes:
hugo server --disableFastRender
```