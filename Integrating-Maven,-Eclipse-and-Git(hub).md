The projects setup can be done either in command line and later be integrated to Eclipse, or done all from Eclipse itself. The next sections describe each way.

Whichever way you go, the main point is that, *you never have to have multiple copies/versions of PDQ locally*.
Any sort of branching/versioning experimental stuffs, can and should be done through git, to avoid messing things up.

## Outside Eclipse

Choose a location of your drive where the PDQ project will be clone from github. Online tutorials recommend not to clone directly in your Eclipse workspace. This post follows the recommendation, however, if you have already clone PDQ into your workspace, it should not be a major issue.

Type the following commands after replacing [GitUserName] with your github user name:

	cd /path/to/git/folder/
	git clone https://[GitUserName]@github.com/michaelbenedikt/pdq.git

(If you would like to use SSH instead of https, you type 
         git@github.com:michaelbenedikt/pdq.git 
Note that for SSH you need to have your ssh key stored in your github account - details here: https://help.github.com/articles/connecting-to-github-with-ssh/)


Following this, you should have:

	ls /path/to/git/folder/
	pdq

To work in command line, you are done. For further help and git and our internal process, read [this](https://github.com/michaelbenedikt/pdq/wiki/Git-Process).

## Importing the projects to Eclipse

From Eclipse menu bar, open `File > Import`. 
Then, on the popup window, choose `Git > Projects from Git`

<img src="https://staff.aist.go.jp/julien.leblay/share/pdq/dev-support/image1.png" width="600">

From the following window, we can either import from the local repo we just created or directly from github.
We will do the former now, and the latter in the next section.

Choose `Existing local repository`, 

<img src="https://staff.aist.go.jp/julien.leblay/share/pdq/dev-support/image2.png" width="600">

then `Add`. Now you get to select where your repository is stored locally.
Tick the box corresponding to `/path/to/git/folder/pdq/.git`,
press `Finish`, then select `pdq`

<img src="https://staff.aist.go.jp/julien.leblay/share/pdq/dev-support/image3.png" width="600">

Then next window, lets you decide which level of the project hierarchy you want to import into Eclipse.
Choose the top level (Working tree...), and `Import as general project`.

<img src="https://staff.aist.go.jp/julien.leblay/share/pdq/dev-support/image4.png" width="600">

Then next windows, will ask how you want to name the project in Eclipse.

<img src="https://staff.aist.go.jp/julien.leblay/share/pdq/dev-support/image5.png" width="600">

Leave it to `pdq` and press `Finish`.
Now in Eclipse, you should have something like this:

<img src="https://staff.aist.go.jp/julien.leblay/share/pdq/dev-support/image6.png" width="600">

Now go back to the Eclipse menu bar's `File > Import`, and choose `Maven > Existing Maven Projects`

<img src="https://staff.aist.go.jp/julien.leblay/share/pdq/dev-support/image7.png" width="600">

In the next windows, set the `Root directory` to `/path/to/git/folder/pdq`,
then check all PDQ sub-projects, 

<img src="https://staff.aist.go.jp/julien.leblay/share/pdq/dev-support/image8.png" width="600">

Voila. You are done. This is what your workspace should look like.

<img src="https://staff.aist.go.jp/julien.leblay/share/pdq/dev-support/image9.png" width="600">

Note that, the process was done on the whole tree, whose root is currently `master`.
`master` does not yet have a `reasoning` project, so you will have to reimport the
reasoning project separately after you switch to the `review` branch for the first time.

## Importing directly from github to Eclipse

If you don't want the trouble of the command line's first section, you 
can import the project directly from github into Eclipse.

For this, proceed as before skipping the first section, 
and choosing `Clone URI` instead of `Existing local repository`, in the second step.

<img src="https://staff.aist.go.jp/julien.leblay/share/pdq/dev-support/image10.png" width="600">

After that you will have to input the project github URI, with credential, 
and tell the system when to pdq the local repository, 
which corresponds to the `/path/to/git/folder/pdq` folder used in Section 1.
The rest if the same as Section 2.

## Additional notes on branch switching

From now on, you never have to create additional "copies" of the projects any where.
You can create and switch branches, either from Eclipse or command line.
Note that, even if you switch branches from command line (i.e. outside Eclipse), 
Eclipse will recognise and update the branch display near each project (although this often takes a few seconds).

When switching branches from Eclipse, you have to right click on any of the projects, 
and tell which branch you want to switch to. This will switch branch for all the projects at the same time, even if you right-clicked on a single project.
The import process described in Section 2 does not pull all remote branch by default, 
so Eclipse might you to checkout the remote branch locally the first time you switch to it.

<img src="https://staff.aist.go.jp/julien.leblay/share/pdq/dev-support/image11.png" width="800">

## External resources.

You can find further explanations here:
http://stackoverflow.com/questions/4869815/importing-a-maven-project-into-eclipse-from-git

If you get an error installing the m2e-git connector, a possible way to correct it is here:
http://stackoverflow.com/questions/20439376/maven-m2e-egit-install-failure-under-kepler

To do number (2) above, after you switch to the JAVA view, you will have to refresh, clean, and build and your entire workspace.
