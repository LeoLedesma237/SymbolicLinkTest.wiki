## Welcome to the SymbolicLinkTest wiki!

This is a brief overview on how to set up the SymbolicLinkTest repository on your computer. You will need to do the following:

1. Download GitHub Desktop (google)

2. Pull the GitHub Repository to your local computer. Use the Clone Repository option and paste in  `https://github.com/LeoLedesma237/SymbolicLinkTest`

3. Download R and RStudio if you haven't already...

4. Have OneDrive installed.

5. Next, go to the [SharePoint url](https://uofh.sharepoint.com/sites/times/ONR/Shared%20Documents/Forms/AllItems.aspx) and sync the data to your local computer. You will need to login to OneDrive to do this. 

6. Create the 'SharePoint1' symbolic link. Use the R snippet below to help you create the link (mainly because the folder name is stupid and can't be renamed), just add in the pathway to where your repository is and the pathway to where your data is located. On Mac, right click on the pathway to copy it over. Afterwards, type each piece into terminal with spaces between them. 

```
# Include SymbolicLinkTest in the name
scripts = '/Users/leandroledesma/Documents/Github/SymbolicLinkTest'

# Do not include the god awful 'UH-ONR - Documents' into the name
data = '/Users/leandroledesma/Library/CloudStorage/OneDrive-SharedLibraries-UniversityOfHouston/'


#######
####### This is aumtomatic
#######

symlin <- paste0("ln -s")
first <- paste0(data, "UH-ONR\\ \\-\\ Documents")  # Note: Two backslashes for escaping in the string

#####
##### Paste these one at a time into your terminal
#####

# Paste these into your Terminal (add a space between each one)
cat(symlin)
cat(first)
cat(scripts)
```

7. Create a `.gitignore` file. Do this by setting your working directory `cd /Users/leandroledesma/Documents/Github/SymbolicLinkTest` then type in `touch .gitignore` into the terminal. When the file is created type 'SharePoint1' inside of it. If you mess this part up you can always type in `git rm --cached SharePoint1` into the terminal. 

8. Change the name of your SymbolicLink to 'SharePoint1'

9. Run the R-script

## Other information

Let's say you synced data to another computer as a test but now you want that data gone. Set the working directory for where the OneDrive folders are 

```
cd /Users/leandroledesma/Library/CloudStorage/
```

Now delete the folders

```
sudo rm -r OneDrive-SharedLibraries-UniversityOfHouston
sudo rm -r OneDrive-UniversityOfHouston

```
