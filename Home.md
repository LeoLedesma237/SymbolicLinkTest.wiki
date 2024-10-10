Welcome to the SymbolicLinkTest wiki!

This is a brief overview on how to set up the SymbolicLinkTest repository on your computer. You will need to do the following:


1. Download GitHub Desktop (google)

2. Pull the GitHub Repository to your local computer. Use the Clone Repository option and paste in  `https://github.com/LeoLedesma237/SymbolicLinkTest`

- Next, go to the [SharePoint url](https://uofh.sharepoint.com/sites/times/ONR/Shared%20Documents/Forms/AllItems.aspx) and sync the data to your local computer. You will need to login to OneDrive to do this. 

- Now we will need to create SymbolicLinks. Use the R snippet below to help you create the link you need, just add in the pathway to where your repository is and the pathway to where your data is located. On Mac, right click on the pathway to copy it over. 

```
# Include SymbolicLinkTest in the name
scripts = '/Users/leandroledesma/Documents/Github/SymbolicLinkTest'

# Do not include the god awful 'UH-ONR - Documents' into the name
data = '/Users/leandroledesma/Library/CloudStorage/OneDrive-SharedLibraries-UniversityOfHouston'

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

- Next create a `.gitignore` file. Go to the working directory on your scripts `cd` space [your pathway here]. The type this in `touch .gitignore`. Inside of type in `SharePoint1`. If you mess this part you can always type in `git rm --cached SharePoint1` into the terminal. 

- Next, change the name of your SymbolicLink to 'SharePoint1'

- Finally, run the script- you are ready to go. 