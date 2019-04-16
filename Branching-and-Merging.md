This is a looong overdue explanation on how to Branch and Merge -- EVERYONE should follow this protocol (including Corey).

DO NOT WORK ON THE MASTER BRANCH

you should make a branch with your own name.  if you have multiple branches, consider deleting them, or merging them into one.

this is typical of most studios above a 

MERGING:

Let's say Kiara and Alex were both working on art things, committing and pushing to their own branches (named "Kiara" and "Alex"  after every animation that they made, and Kiara wants to use Alex's assets.

Kiara should commit and push her changes:
git commit -m "Avatar animation changes" 
git push origin Kiara

(assuming her branch is named Kiara)

then, she should run 

git merge Alex

to merge Alex's branch with her own

If we have conflicts in binary files (pretty much anything that isn't code), we will need to choose which person's files to keep.  Hopefully there aren't too many files - you need to follow this process If you're ever worried about a big merge, you can create an archive of the entire unity project before you start the process, and there are ways to go "back in time" to previous git commits.

Let's say that we're done with the feature we were working on, we've pushed to our branch, and want to merge it with the master - to do this, we need to submit a pull request.

Go onto the github website. Go to branches, and navigate to your own branch 
![](https://i.imgur.com/1T93DCA.png)



