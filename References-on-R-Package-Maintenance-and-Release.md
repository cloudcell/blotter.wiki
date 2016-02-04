### Roadmap*

1. Creation of monotonically increasing commit numbers (to use the commit number as the tertiary digit group of the package number). Solutions must suit even branched git repos.  

  **Solution Options:**  
  * Use only one branch for numbering commits (say, "master" branch)  
  * Version numbers from git infos: http://stackoverflow.com/a/11660153/2566284 & https://github.com/Falkor/latex_tutorial
  * Mapping git hexadecimal commits to decimal version numbers: https://gitversion.readthedocs.org/en/latest/more-info/how-it-works/
  * Transfer from SVN to Git: http://stackoverflow.com/questions/4120001/what-is-the-git-equivalent-for-revision-number  
  * Transfer from SVN to Git: "fake revision numbers" http://stackoverflow.com/a/10875137/2566284
  * OSGi advice (use date/time): http://stackoverflow.com/a/12113293/2566284
  * Revision number of Git to sequential number: "Sequential numbers cannot be archived with the distributed architecture of Git." https://www.redmine.org/boards/2/topics/48426?r=48427

2. Integration to Travis: to insert that commit number post-commit into the DESCRIPTION file (potentially using python).  

  **Solution Options:**  
  * https://github.com/peritus/bumpversion  

3. Integration to Travis: run roxygen on commits in Travis (to avoid doing that manually), and commit the docs.  

  **Solution Options:**  
  * A bash script that runs roxygen and commits the result to a "release" github repo (or branch within the same repo) (check whether this is possible)


### R Package Build Workflow
![build-workflow](https://usercontent.irccloud-cdn.com/file/XmEW4xt9/ZP1DKiCm38NtEeKkm0MoO0CTw8AVIKkt7UEen4DifvBSSdnSyaUdOSh6riXFpz-JVBhG6ZOUVGpHrXmzeN8YWDnMPrrhWkAR40ESJhovnOV7xPCH9IxGHk-T2XYhxc2KfZU0iJpDhDaSd1Ge52f1YOaj2LGqCpYskXc0xkv_BgaX8rGWqpwH.png)  
[Edit Diagram](http://www.plantuml.com/plantuml/form?url=http://plantuml.com:80/plantuml/png/ZP1DKiCm38NtEeKkm0MoO0CTw8AVIKkt7UEen4DifvBSSdnSyaUdOSh6riXFpz-JVBhG6ZOUVGpHrXmzeN8YWDnMPrrhWkAR40ESJhovnOV7xPCH9IxGHk-T2XYhxc2KfZU0iJpDhDaSd1Ge52f1YOaj2LGqCpYskXc0xkv_BgaX8rGWqpwHg61iAjmiojNovHbthg4pc5uEKpdHu81puN3EDNXS0md9l-UqSJUxbd-HN5fSHHas-q61ECko2Ntfa6T6cDhgHtQ_MDsLozVrl6gogw9Dde8QTJ7yjOGsIPsrt2SxEgqpnt74-1MZC_W6)
***

_* Roadmap of maintaining R packages on GitHub based on #R-Finance ([@freenode](http://freenode.net/)) IRC community discussions_