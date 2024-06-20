git commands

git log --< gives history of repository

git status --< status of the repository

#Git push Request 

Branch protection rules 

1 --> open settings in github repository --> select Branches --> classic Branch protection rules  --> enable pull request before pushing 

git branch
* main
PS R:\git-rsr> git checkout -b dept-branch
Switched to a new branch 'dept-branch'
PS R:\git-rsr> git branch

![Screenshot (736)](https://github.com/RAGUNATHRS/21ECR156_RSR/assets/99772858/31d93199-a9e9-410d-b418-52e8a1cd6947)

git checkout main (moving to main branch)

git checkout -b dept2-branch (creating new branch )

## PS R:\git-rsr> git push -u origin dept-branch
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 8 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 312 bytes | 312.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
remote:
remote: Create a pull request for 'dept-branch' on GitHub by visiting:
remote:      https://github.com/RAGUNATHRS/21ECR156_RSR/pull/new/dept-branch
remote:
To https://github.com/RAGUNATHRS/21ECR156_RSR.git
 * [new branch]      dept-branch -> dept-branch
branch 'dept-branch' set up to track 'origin/dept-branch'.
PS R:\git-rsr> git add .
PS R:\git-rsr> git commit -m "new111"
On branch dept-branch
Your branch is up to date with 'origin/dept-branch'.

nothing to commit, working tree clean
PS R:\git-rsr> git push origin dept-branch
Everything up-to-date
PS R:\git-rsr>
 ##

