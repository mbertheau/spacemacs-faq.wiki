# Spacemacs FAQ

I wanted people who are new to Spacemacs quickly find answers to short questions, so I started this FAQ. As far as I know, so far no official Spacemacs FAQ exists. I hope eventually this document will be either replaced or merged into the official Spacemacs repo.

#### How do I install an Emacs package from github? #package #github <br>
**A:** (since version 0.104) In `.spacemacs` add a line for the package to `dotspacemacs-additional-packages` like this:

```elisp
dotspacemacs-additional-packages
'(
  (mypackage :location (recipe :fetcher github :repo "githubuser/mypackage"))
 )
```

Details: https://github.com/milkypostman/melpa#recipe-format
#### How do I rename a file that's tracked by git that I'm editing already? #file #rename #git <br>
**A:** (since version 0.103) Use <kbd>SPC : magit-file-rename</kbd>.

#### How can I learn how to use spacemacs? #tutorial <br>
**A:** Try <kbd>SPC f e h</kbd> and select the Spacemacs Starter Guide. If you're new to modal editing as popularized by vim, try the Evil Emacs Tutorial with `SPC h T`.

#### How do I use a function of a package in `dotspacemacs/user-config` before the package is loaded? <br>
**A:** Wrap it in `with-eval-after-load` like this:

```elisp
(with-eval-after-load 'helm (helm-autoresize-mode 1))
```

#### How do I set indentation or other settings per directory? <br>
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

#### Pasting using <kbd>p</kbd> two and more times does strange things
**A:** This is the paste micro-state, cycling through your previous yanks. Details: https://github.com/syl20bnr/spacemacs/issues/2948

#### How do I clean the recent files list?
**A:** <kbd>M-:</kbd> `(setq recentf-list nil)`

#### How do I use a stable package version from melpa-stable instead of the bleeding edge version from melpa?
**A:** https://github.com/syl20bnr/spacemacs/issues/3001#issuecomment-140694870

#### My django templates are highlighted as HTML only.
**A:** https://github.com/syl20bnr/spacemacs/issues/3058#issuecomment-141038873