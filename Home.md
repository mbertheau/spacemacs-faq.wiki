Welcome to my Spacemacs FAQ!

## How do I install an emacs package from github?

In `.spacemacs` change `dotspacemacs-additional-packages` to include a line like this:

```elisp
(cool-package :location (recipe :fetcher github :repo "username/reponame"))
```