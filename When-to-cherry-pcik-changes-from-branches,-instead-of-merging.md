Right now the branch size-estimation has a subproject called cardinality while our master branch called "review", does not have cardinality. We have two goals: keep the branches in sync, but not reintroduce cardinality (and other deleted code) in review. Hence we should periodically merge from review into sizeestimation, but never merge from sizeestimation into review. 

In general we should implement a change at the highest level where it is applicable. However, if the change has been implemented in, say, sizeestimation, and then we find out we want to to make it into review, we either redo the change manually in review (and then merge review into sizeestimation), or use the cherry pick command described [here](http://stackoverflow.com/questions/449541/how-do-you-merge-selective-files-with-git-merge),  which allows you to pick particular commits made in sizeestimation and re-commit them in review but without merging.

An even more proper way of always committing changes anywhere is by creating new branches. See [here](https://github.com/michaelbenedikt/pdq/wiki/Git-Process#a-typical-bug-fix-on-some-branch-master-or-staging-or-other-that--needs-a-review).


