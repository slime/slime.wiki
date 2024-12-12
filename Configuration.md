# Consult
Slime can integrate with [consult](https://elpa.gnu.org/packages/consult.html) to provide fuzzy search of your REPL history using Vertico or whatever emacs completion system you use by setting:
```
(add-to-list 'consult-mode-histories
             '(slime-repl-mode slime-repl-input-history
               slime-repl-input-history-index comint-bol))
``` 