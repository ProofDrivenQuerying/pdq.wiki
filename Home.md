This is a place for us to share permanent information and documentation that does not go into the sources directly.



[CURRENTLY THIS IS OBSELETE]

 1. `master` is the official, most stable version. No one works directly on it.
 2. `staging` is the *active* development branch gathering the changes, to be merged to `master`.
 3. branches are spun off from `staging`'s only, and used for any new features (only one exception a bug found on `master` must fixed on a branch of `master`)
 4. `staging` gets refactorings, and minor improvements (missing comments, unit tests)
 5. Changes on `master`/`staging` must be merged regularly back to all active branches.
 6. Changes to branches must undergo proper code review before being merged to `staging`/`master`.
