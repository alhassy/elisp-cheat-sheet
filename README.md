<h1 align="center">Elisp Cheat Sheet</h1>

<p align="center">
<a href="https://alhassy.com/elisp-cheat-sheet"><img src="https://img.shields.io/badge/HTML-colourful_web_page-blueviolet?logo=gnuemacs&logoColor=white" alt="Read it as a colourful web page"></a>
<a href="https://alhassy.com/elisp-cheat-sheet.pdf"><img src="https://img.shields.io/badge/PDF-colourful_cheat_sheet-success?logo=gnuemacs&logoColor=white" alt="Get it as a colourful PDF"></a>
</p>

A quick reference to the core language of Emacs ---Editor MACroS.

By way of example, we can treat *code* as *data*, and so make our own syntax:

```emacs-lisp
;; Noisy parens!
(let ((x "5")) (message x))

;; Better.
(let1 x "5" (message x))

;; How?
(defmacro let1 (var val &rest body)
  `(let ((,var ,val)) ,@body))
```

The sheet covers functions, quotes & quasi-quotes, variables, lists, setters, records, blocks & early exits,
conditionals, loops, exceptions, overloading, macros, and how to write a REPL in one line. It's mostly Common Lisp in
Elisp syntax, based on reading [Land of Lisp](http://landoflisp.com/).

## How it's made

[`CheatSheet.org`](CheatSheet.org) is the one source of both the web page and the PDF.
[My blog](https://alhassy.com) publishes them, so neither is ever stale; the PDF's look is that of
[`ox-cheat-sheet`](https://github.com/alhassy/ox-cheat-sheet), an Org-mode exporter with which you can make your own
sheets. To make the PDF yourself: install that, open `CheatSheet.org` in Emacs, and press <kbd>C-c C-e K O</kbd>.

(The directory `CheatSheet.pdf/` and `index.html` only forward the old addresses to the new ones.)

Found a mistake? [Tell us](https://github.com/alhassy/ElispCheatSheet/issues)!
