Being able to share code is the primary use for github. Since code is often being changed, we will learn how to **pull** code to make sure we have the newest version. We will learn how to upload our changed code to github, by **committing and pushing**. If multiple people are working on the same part of code and end up with different results, we will learn how to take the two versions and put them together, by **merging**. Finally, we will learn how to **squash commits** into one commit that can be pushed. 

## Pulling 
Always begin your work session by pulling code, and sometimes periodically during you writing code if you know other people are also pushing and uploading code. 
In the package explorer tab, right click on your project (this is the top level) > Team > Pull. If everything is up to date it will send a little message, or it will add in any new code your team mates have pushed. 

<object width="425" height="350">
  <param name="movie" value="http://imgur.com/a/Zgmsp" />
  <param name="wmode" value="transparent" />
  <embed src="http://imgur.com/a/Zgmsp"
         type="application/x-shockwave-flash"
         wmode="transparent" width="425" height="350" />
</object>

## Committing and Pushing 
Before we upload and share our code with github we want to make sure all our code and tests work. You can quickly check your test by clicking on your test in the outline tab. You can quickly hold down the option, command, and x keys. Then click the t key. You can also right click > Run As > J-Unit Test. As long as your console is correct and the J-Unit test bar is green you are ready to continue. 



Go to the Git Staging tab, if you don't already have that open in the menu bar go to Window > Show View > Other > Git > Git Staging. This will show up with a list of un-pushed classes. The classes with a `>` symbol in front of it are the ones that you have been working on and will probably . Drag the ones you want to commit to the second box. You always want to include a commit message to explain what you changed. If you are solving a specific issue, type the issue name first. Keep the first line very short, skip a line, and then elaborate if needed. 



You have a choice to commit or to commit and push. Commiting will save your changes, but only you can see them. You often want to commit in small chunks because it will save your commits. Meaning if something goes wrong you can go to one of those commits as a earlier version. By pushing you are uploading your code to github so everyone on your team can see and use your code. 



By pushing, your can now see your commit on github. 



After pushing your code, if you are finished with an issue assigned to you, make sure to close the issue. 



## Merging 
If two people are working on the same bit of code, they are probably going to come up with different answers. For example, lines 50-54 on Rebecca's computer look different than lines 50-54 on Jackie's computer. The first person to commit and push gets to keep their code, while the second person has to merge. They have to take their code and mix into the first person's so it makes lines 50-54 the same on all computers. 


## Squashing Commits 
If you have multiple commits but haven't pushed them yet. You can squash them into a single commit which you can then upload. This is often helpful if you are working on an issue and want one commit to upload and finish the issue. 

See More on the "bit about git" page