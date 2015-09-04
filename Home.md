# A Spacemacs FAQ

I want people who are new to Spacemacs to find quick answers to short questions, so I started this FAQ. There's no official Spacemacs FAQ as far as I know. I hope that eventually an official Spacemacs FAQ will replace this one.

### How do I install an emacs package from github?

\#package #github

(since version 0.104) In `.spacemacs` add a line for the package to `dotspacemacs-additional-packages` like this:

```elisp
dotspacemacs-additional-packages
'(
  (mypackage :location (recipe :fetcher github :repo "githubuser/mypackage"))
 )
```

### How do I rename a file that's tracked by git that I'm editing already?

\#file #rename #git

(since version 0.103) Use <kbd>SPC : magit-file-rename</kbd>.