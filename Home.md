Welcome to my Spacemacs FAQ!

## How do I install an emacs package from github?

(since version 0.104) In `.spacemacs` add a line for the package to `dotspacemacs-additional-packages` like this:

```elisp
dotspacemacs-additional-packages
'(
  (mypackage :location (recipe :fetcher github :repo "githubuser/mypackage"))
 )
```