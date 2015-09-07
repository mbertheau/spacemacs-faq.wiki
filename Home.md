# A Spacemacs FAQ

I want people who are new to Spacemacs to find quick answers to short questions, so I started this FAQ. There's no official Spacemacs FAQ as far as I know. I hope that eventually an official Spacemacs FAQ will replace this one.

**Q:** How do I install an emacs package from github? #package #github <br>
**A:** (since version 0.104) In `.spacemacs` add a line for the package to `dotspacemacs-additional-packages` like this:

```elisp
dotspacemacs-additional-packages
'(
  (mypackage :location (recipe :fetcher github :repo "githubuser/mypackage"))
 )
```

**Q:** How do I rename a file that's tracked by git that I'm editing already? #file #rename #git <br>
**A:** (since version 0.103) Use <kbd>SPC : magit-file-rename</kbd>.

**Q:** How can I learn how to use spacemacs? #tutorial <br>
**A:** Try <kbd>SPC f e h</kbd> and select the Spacemacs Starter Guide. If you're new to modal editing as popularized by vim, try the Evil Emacs Tutorial with `SPC h T`.

**Q:** How do I use a function of a package in `dotspacemacs/user-config` before the package is loaded? <br>
**A:** Wrap it in `with-eval-after-load` like this:

```elisp
(with-eval-after-load 'helm (helm-autoresize-mode 1))
```

**Q:** How do I set indentation or other settings per directory? <br>
**A:** First, define a directory class with the settings you need:

```elisp
(dir-locals-set-class-variables
 'machtfit '((nil . ((pyvenv-workon . "machtfit")
                     (fill-column . 100)
                     (flycheck-flake8rc . "tox.ini")))))
```

Then assign the directory class to the directory:

```elisp
(dir-locals-set-directory-class
 "~/src/machtfit/" 'machtfit)
```