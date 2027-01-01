<h1 align="center">Elisp Cheat Sheet</h1>

<p align="center">
<a href="https://alhassy.com/elisp-cheat-sheet"><img src="https://img.shields.io/badge/HTML-colourful_web_page-blueviolet?logo=gnuemacs&logoColor=white" alt="HTML: colourful web page"></a>
<a href="https://alhassy.com/elisp-cheat-sheet.pdf"><img src="https://img.shields.io/badge/PDF-colourful_cheat_sheet-success?logo=gnuemacs&logoColor=white" alt="PDF: colourful cheat sheet"></a>
</p>

<p align="center">
<a href="https://alhassy.com/elisp-cheat-sheet"><img src="docstring-tooltips.png" width="450" alt="The web page, where hovering over a function shows its docstring" title="See the web page"></a>
</p>

A quick reference to the core language of Emacs ---Editor MACroS. The entire sheet is below; it's also a
[web page](https://alhassy.com/elisp-cheat-sheet), and a [PDF](https://alhassy.com/elisp-cheat-sheet.pdf) to print.

*Everything is a list!*

-   To find out more about `name` execute `(describe-symbol 'name)`!
    -   After the closing parens invoke <kbd style="border-color: red">C-x C-e</kbd> to evaluate.
-   To find out more about a key press, execute <kbd style="border-color: red">C-h k</kbd> then the key press.
-   To find out more about the current mode you're in, execute <kbd style="border-color: red">C-h m</kbd> or `describe-mode`. Essentially a comprehensive yet terse reference is provided.


## Functions

-   Function invocation: `(f x₀ x₁ … xₙ)`. E.g., `(+ 3 4)` or `(message "hello")`.
    -   After the closing parens invoke <kbd style="border-color: red">C-x C-e</kbd> to execute them.
    -   *Warning!* Arguments are evaluated **before** the function is executed.
    -   Only prefix invocations means we can use `-,+,*` in *names* since `(f+*- a b)` is parsed as applying function `f+*-` to arguments `a, b`.
        
        E.g., `(1+ 42) → 43` using function *named* `1+` &mdash;the ‘successor function’.

-   Function definition:
    
    ```elisp
    ;; “de”fine “fun”ctions
    (defun my-fun (arg₀ arg₁ … argₖ)         ;; header, signature
      "This function performs task …"       ;; documentation, optional
      …sequence of instructions to perform… ) ;; body
    ```
    
    -   The return value of the function is the result of the last expression executed.
    -   The documentation string may indicate the return type, among other things.

-   Anonymous functions: `(lambda (arg₀ … argₖ) bodyHere)`.
    
    <div style="column-count: 2; column-rule: 1px solid black;">
    
    ```elisp
    ;; make, then invoke way later
    (setq my-f (lambda (x y) (+ x y)))
    (funcall my-f 1 2) ;; ⇒ 3
    ;; (my-f 1 2) ;; invalid!
    ```
    
    ```elisp
    ;; make and immediately invoke
    (funcall (lambda (x y) (+ x y))
             1 2)
    
     ;; works, but is deprecated
    ((lambda (x y) (+ x y)) 1 2)
    ```
    
    </div>

Functions are first-class values *but* variables and functions have **separate namespaces** &mdash;“Elisp is a Lisp-2 Language”. The function represented by the name *g* is obtained by the call `(function g)`, which is also denoted `#'g`. The sharp quote behaves like the usual quote but causes its argument to be compiled. `lambda` is a macro that calls `function` and so there is rarely any need to quote lambdas. If `h` is a variable referring to a function, then `(funcall h x₀ … xₙ)` calls that function on arguments `xᵢ`.

|                                                              |
|------------------------------------------------------------- |
| `(apply 'g x₀…xₖ '(xₖ…xₙ)) ≈ (funcall #'g x₀…xₙ) ≈ (g x₀…xₙ)` |

```emacs-lisp
;; Recursion with the ‘tri’angle numbers: tri n = Σⁿᵢ₌₀ i.
(defun tri (f n) (if (<= n 0) 0 (+ (funcall f n) (tri f (- n 1)))))
(tri #'identity 100)           ;; ⇒ 5050
(tri (lambda (x) (/ x 2)) 100) ;; ⇒ 2500

;; Run “C-h o tri” to see TWO items! Location determines dispatch.
(setq tri 100) (tri #'identity tri)      ;; ⇒ 5050
(setq tri (lambda (x) x)) (tri tri 100)  ;; ⇒ 5050
```

-   Use `funcall` or `apply` to call functions bound to variables.
-   Refer to functions outside of function calls by using a sharp quote, `#'`.

We may have positional `optional` arguments, or optional but named arguments &mdash;for which position does not matter. Un-supplied optional arguments are bound to `nil`.

<div style="column-count: 2; column-rule: 1px solid black;">

```emacs-lisp
(cl-defun f (a &optional b (c 5))
   (format "%s %s %s" a b c))

(f 'a)       ;; ⇒ "a nil 5"
(f 'a 'b)    ;; ⇒ "a b 5"
(f 'a 'b 'c) ;; ⇒ "a b c"
```

```emacs-lisp
(cl-defun g (a &key (b 'nice) c)
   (format "%s %s %s" a b c))

(g 1 :c 3 :b 2) ;; ⇒ "1 2 3"
(g 1 :c 3)      ;; ⇒ "1 nice 3"
```

</div>

Keywords begin with a colon, `:k` is a constant whose value is `:k`.


## Quotes, Quasi-Quotes, and Unquotes

Quotes: `'x` refers to the *name* rather than the *value* of `x`.

-   This is superficially similar to pointers: Given `int *x = …`, `x` is the name (address) whereas `*x` is the value.
-   The quote simply forbids evaluation; it means *take it literally as you see it* rather than looking up the definition and evaluating.
-   Note: `'x ≈ (quote x)`.

Akin to English, quoting a word refers to the word and not what it denotes.

This lets us treat *code* as *data*! E.g., `'(+ 1 2)` evaluates to `(+ 1 2)`, a function call, not the value `3`! Another example, `*` is code but `'*` is data, and so `(funcall '* 2 4)` yields 8.

*Elisp expressions are either atoms or function application &ndash;nothing else!*

‘Atoms’ are the simplest objects in Elisp: They evaluate to themselves; e.g., `5, "a", 2.78, 'hello, [1 "two" three]`.

An English sentence is a list of words; if we want to make a sentence where some of the words are parameters, then we use a quasi-quote &ndash;it's like a quote, but allows us to evaluate data if we prefix it with a comma. It's usually the case that the quasi-quoted sentence happens to be a function call! In which case, we use `eval` which executes code that is in data form; i.e., is quoted.

Macros are essentially functions that return sentences, lists, which may happen to contain code.

<div style="column-count: 2; column-rule: 1px solid black;">

```emacs-lisp
;; Quotes / sentences / data
'(I am a sentence)
'(+ 1 (+ 1 1))

;; Executing data as code
(eval '(+ 1 (+ 1 1)))  ;; ⇒ 3
```

```emacs-lisp
(setq name "Jasim")

;; Quasi-quotes: Sentences with a
;; computation, code, in them.
`(Hello ,name and welcome)
`(+ 1 ,(+ 1 1))  ;; ⇒ (+ 1 2)
```

</div>

As the final example shows, Lisp treats data and code interchangeably. A language that uses the same structure to store data and code is called ‘homoiconic’.


## Reads

-   [How to Learn Emacs: A Hand-drawn One-pager for Beginners / A visual tutorial](http://sachachua.com/blog/wp-content/uploads/2013/05/How-to-Learn-Emacs-v2-Large.png)
-   [Learn Emacs Lisp in 15 minutes](https://emacs-doctor.com/learn-emacs-lisp-in-15-minutes.html), or [many another language](https://learnxinyminutes.com/)
-   [An Introduction to Programming in Emacs Lisp](https://www.gnu.org/software/emacs/manual/html_node/eintr/index.html#Top); also, [Land of Lisp](http://landoflisp.com/)
-   [GNU Emacs Lisp Reference Manual](https://www.gnu.org/software/emacs/manual/html_node/elisp/index.html#Top)


## Variables

-   Global Variables, Create & Update: `(setq name value)`.
    
    -   Generally: `(setq name₀ value₀ ⋯ nameₖ valueₖ)`.
    
    Use `defvar` for global variables since it permits a documentation string &ndash;but updates must be performed with `setq`. E.g., `(defvar my-x 14 "my cool thing")`.
    
    |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
    |------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
    | `(setq x y) ≈ (set (quote x) y)` |
    
    Variables are assigned with `set`, which takes a quoted identifier, so that it's not evaluated, and a value to associate to that variable. “set quoted”, `setq`, avoids the hassle of quoting the name. More generally, `(set sym v)` assigns the *value of* `sym` to have the value `v`.

-   Local Scope: `(let ((name₀ val₀) … (nameₖ valₖ)) bodyBlock)`.
    -   `let*` permits later bindings to refer to earlier ones.
    -   The simpler `let` indicates to the reader that there are no dependencies between the variables.
    -   let ≈ parallel; let\* ≈ sequential.
    -   Local functions declared with `cl-flet`, or `cl-labels` if they call themselves; e.g., `(cl-flet ((go (x) (+ 2 x))) (go 3))`.

-   Any sequence of symbols is a valid identifier, including `x, x-y/z, --<<==>>--` and even `∀∃`. Elisp names are case sensitive.

-   Files should start with `;; -*- lexical-binding: t; -*-`, so that a local variable is only visible where it's written. Otherwise, in Emacs 30 and older, or for any variable made by `defvar`, Elisp is *dynamically scoped*: The caller's locals are accessible!
    
    ```emacs-lisp
    (defvar work nil) (defvar a nil) ;; Hence, dynamically scoped.
    
    (defun woah ()
      "If any caller has a local ‘work’, they're in for a nasty bug
       from me! Moreover, they better have ‘a’ defined in scope!"
      (setq work (* a 111))) ;; Benefit: Scoped configuration.
    
    (defun add-one (x)
      "Just adding one to input, innocently calling library method ‘woah’."
      (let ((work (+ 1 x)) (a 6))
        (woah) ;; May change ‘work’ or access ‘a’!
        work
      )
    )
    
    (add-one 2) ;; ⇒ 666
    ```


## Lists and List-Like Structures

-   Produce a syntactic, un-evaluated list, we use the single quote: `'(1 2 3)`.

-   Construction: `(cons 'x₀ '(x₁ … xₖ)) → (x₀ x₁ … xₖ)`.

-   Head, or *contents of the address part of the register*: `(car '(x₀ x₁ … xₖ)) → x₀`.

-   Tail, or *contents of the decrement part of the register*: `(cdr '(x₀ x₁ … xₖ)) → (x₁ … xₖ)`.

By way of example:

|                                                                            |
|--------------------------------------------------------------------------- |
| `(cons 1 (cons "a" (cons 'nice nil))) ≈ (list 1 "a" 'nice) ≈ '(1 "a" nice)` |

Since variables refer to literals and functions have lambdas as literals, we can produce forms that take functions as arguments. E.g., the standard `mapcar` may be construed:

```emacs-lisp
(defun my-mapcar (f xs)
  (if (null xs) xs
   (cons (funcall f (car xs)) (my-mapcar f (cdr xs)))))

(my-mapcar (lambda (x) (* 2 x)) '(0 1 2 3 4 5)) ;; ⇒ (0 2 4 6 8 10)
(my-mapcar 'upcase '("a" "b" "cat")) ;; ⇒ ("A" "B" "CAT")
```

Pairs: `(x . y) ≈ (cons x y)`.

An association list, or alist, is a list formed of such pairs. They're useful for any changeable collection of key-value pairs. The `assoc` function takes a key and an alist and returns the first pair having that key. In the end, alists are just lists.

(Rose) Trees in lisp are easily formed as lists of lists where each inner list is of length 2: The first symbol is the parent node and the second is the list of children.

Lists are formed by chains of cons cells, so getting and setting are very slow; likewise for alists. If performance is desired, one uses arrays and hash tables, respectively, instead. In particular, the performance of arrays and hash tables always requires a constant amount of time whereas the performance of lists and alists grows in proportion with their lengths.

However, the size of an array is fixed &mdash;it cannot change and thus grow&mdash; and hash tables have a lookup cost as well as issues with "hash collisions". Their use is worth it for large amounts of data, otherwise lists are the way to go.

An [array](https://www.gnu.org/software/emacs/manual/html_node/elisp/Arrays.html) is created like a list but using [only square brackets] with getter `(aref arr index)`.

A hash table is created with `(make-hash-table)` with getter `(gethash key table)`.

What if you look up a key and get `nil`, is there no value for that key or is the value `nil`? `gethash` takes a final, optional, argument which is the value to return when the key is not found; it is `nil` by default.


## Generic Setters

Since everything is a list in lisp, if `G` is a way to get a value from variable `x`, then `(setf G e)` updates `x` so that the location `G` now refers to element `e`. Hence, once you have a getter `G` you freely obtain a setter `(setf G ⋯)`.

```emacs-lisp
;; Element update
(setq x (list 0 1 2 3)) ;; x ⇒ (0 1 2    3)
(setf (nth 2 x) 'nice)  ;; x ⇒ (0 1 nice 3)

;; Circular list
(setq y (list 'a 'b 'c)) ;; y ⇒ (a b c)
(setf (cdddr y) y)       ;; y ⇒ (a b c a b . #2)
;; “#2” means repeat from index 2.
(nth 99 y) ;; ⇒ a
```


## Records

If we want to keep a list of related properties in a list, then we have to remember which position keeps track of which item and may write helper functions to keep track of this. Instead we could use a structure.

```elisp
(cl-defstruct X "Record with fields/slots fᵢ having defaults dᵢ"
  (f₀ d₀) ⋯ (fₖ dₖ))

;; Automatic constructor is “make-X” with keyword parameters for
;; initialising any subset of the fields!
;; Hence (expt 2 (1+ k)) kinds of possible constructor combinations!
(make-X :f₀ val₀ :f₁ val₁ ⋯ :fₖ valₖ) ;; Any, or all, fᵢ may be omitted

;; Automatic runtime predicate for the new type.
(X-p (make-X)) ;; ⇒ t
(X-p 'nope)    ;; ⇒ nil

;; Field accessors “X-fᵢ” take an X record and yield its value.

;; Field update: (setf (X-fᵢ x) valᵢ)

(cl-defstruct book
  title  (year  0))

(setq ladm (make-book :year 1993
                      :title "Logical Approach to Discrete Math"))
(book-title ladm) ;; ⇒ "Logical Approach to Discrete Math"
(setf (book-title ladm) "LADM")
(book-title ladm) ;; ⇒ "LADM"
```

Advanced OOP constructs can be found within the CLOS, Common Lisp Object System; which is also used as a research tool for studying OOP ideas.


## Block of Code

Use the `progn` function to treat multiple expressions as a single expression. E.g.,

```elisp
(progn
  (message "hello")
  (setq x  (if (< 2 3) 'two-less-than-3))
  (sleep-for 0 500)
  (message (format "%s" x))
  (sleep-for 0 500)
  23    ;; Explicit return value
)
```

This is like curly braces in C or Java. The difference is that the last expression is considered the ‘return value’ of the block.

Herein, a ‘block’ is a number of sequential expressions which needn't be wrapped with a `progn` form.

-   Lazy conjunction and disjunction:
    
    -   Perform multiple statements but stop when any of them fails, returns `nil`: `(and s₀ s₁ … sₖ)`.
        -   Maybe monad!
    -   Perform multiple statements until one of them succeeds, returns non-`nil`: `(or s₀ s₁ … sₖ)`.
    
    We can coerce a statement `sᵢ` to returning non-`nil` as so: `(progn sᵢ t)`. Likewise, coerce failure by `(progn sᵢ nil)`.

-   Jumps, Control-flow transfer: Perform multiple statements and decide when and where you would like to stop. This is akin to C's `goto`'s; declare a label with `catch` and goto it with `throw`.
    
    -   `(catch 'my-jump bodyBlock)` where the body may contain `(throw 'my-jump returnValue)`;
    
    the value of the catch/throw is then `returnValue`.
    
    -   Useful for when the `bodyBlock` is, say, a loop. Then we may have multiple `catch`'s with different labels according to the nesting of loops.
        -   Possibly informatively named throw symbol is `'break`.
    -   Using name `'continue` for the throw symbol and having such a catch/throw as *the body of a loop* gives the impression of continue-statements from Java.
    -   Using name `'return` for the throw symbol and having such a catch/throw as the body of a function definition gives the impression of, possibly multiple, return-statements from Java &ndash;as well as ‘early exits’.
    -   Simple law: `(catch 'it s₀ s₁ … sₖ (throw 'it r) sₖ₊₁ ⋯ sₖ₊ₙ) ≈ (progn s₀ s₁ ⋯ sₖ r)`.
        -   Provided the `sᵢ` are simple function application forms.

-   `and` and `or` can be thought of as instance of catch/throw, whence they are control flow first and Boolean operations second.
    
    ```emacs-lisp
    (and s₀ ⋯ sₙ e)  ⇒  when all sᵢ are true, do e
    (or  s₀ ⋯ sₙ e)  ⇒  when no sᵢ is true, do e
    ```


## Conditionals

-   Booleans: `nil`, the empty list `()`, is considered *false*, all else is *true*.
    -   Note: `nil ≈ () ≈ '() ≈ 'nil`.
    -   (Deep structural) equality: `(equal x y)`.
    -   Comparisons: As expected; e.g., `(<= x y)` denotes *x ≤ y*.

-   `(if condition thenExpr optionalElseBlock)`
    -   Note: `(if x y) ≈ (if x y nil)`; better: `(when c thenBlock) ≈ (if c (progn thenBlock))`.
    -   Note the else-clause is a ‘block’: Everything after the then-clause is considered to be part of it.
    -   `(if xs ⋯)` means “if xs is nonempty then ⋯” is akin to C style idioms on linked lists.

<div style="column-count: 2; column-rule: 1px solid black;">

```emacs-lisp
(cond
  (test₀
    actionBlock₀)
  (test₁
    actionBlock₁)
  …
  (t                    ;; optional
    defaultActionBlock))
```

```emacs-lisp
;; pattern matching on any type
(defun go (x)
  (pcase x
    ('bob 1972)
    (`(,a ,_ ,c) (+ a c))
    (otherwise "Shucks!")))

(go 'bob)     ;; ⇒ 1972
(go '(1 2 3)) ;; ⇒ 4
(go 'hallo)   ;; "Shucks!"
```

</div>

Avoid nested if-then-else clauses by using a `cond` statement &ndash;a (lazy) generalisation of switch statements: It sequentially evaluates the expressions `testᵢ` and performs only the action of the first true test; yielding `nil` when no tests are true. Or use [pattern matching](http://www.wilfred.me.uk/blog/2017/03/19/pattern-matching-in-emacs-lisp/); which even allows predicates in the case position &mdash;<kbd style="border-color: red">C-h o</kbd> ;-)

Hint: If you write a predicate, think of what else you can return besides `t`; such as a witness to why you're returning truth &ndash;all non-nil values denote true after all. E.g., `(member e xs)` returns the sublist of `xs` that begins with `e`.


## Loops

Let's sum the first `100` numbers in 3 ways.

<div style="column-count: 2; column-rule: 1px solid black;">

```elisp
(let ((n 100) (i 0) (sum 0))
  (while (<= i n)
    (cl-incf sum i) (cl-incf i))
  (message (format "sum: %s" sum)))
```

| C        | Elisp                                                                                                                                                                                                                                                                                                                                        |
|-------- |-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `x += y` | `(cl-incf x y)` |
| `x -= y` | `(cl-decf x y)` |

`y` is optional, and is 1 by default.

</div>

```elisp
;; Repeat body n times, where i is current iteration.
(let ((result 0) (n 100))
  (dotimes (i (1+ n) result) (cl-incf result i)))

;; A for-each loop: Iterate through the list [0..100].
(let ((result 0) (mylist (number-sequence 0 100)))
  (dolist (e mylist result) (cl-incf result e)))
```

In both loops, `result` is optional and defaults to nil. It is the return value of the loop expression. *An example of the above constructs:*

```emacs-lisp
(defun my/cool-function (N D)
  "Sum the numbers less than N that are not divisible by D"
  (catch 'return
    (when (< N 0) (throw 'return 0)) ;; early exit
    (let ((counter 0) (sum 0))
      (catch 'break
        (while t
          (catch 'continue
            (cl-incf counter)
            (cond ((equal counter N)      (throw 'break sum))
                  ((zerop (% counter D))  (throw 'continue nil))
                  (t                      (cl-incf sum counter)))))))))

(my/cool-function  100 3)  ;; ⇒ 3267
(my/cool-function  100 5)  ;; ⇒ 4000
(my/cool-function -100 7)  ;; ⇒ 0
```

The `cl-loop` construct, see [LOOP for Black Belts](http://www.gigamonkeys.com/book/loop-for-black-belts.html), provides immensely many options to form nearly any kind of imperative loop. E.g., Python-style ‘downfrom’ for-loops and Java do-while loops. I personally prefer functional programming, so won't look into this much.


## Exception Handling

We can attempt a dangerous clause and catch a possible exceptional case &ndash;below we do not do so via `nil`&ndash; for which we have an associated handler.

```elisp
(condition-case nil attemptClause (error recoveryBody))

  (ignore-errors attemptBody)
≈ (condition-case nil (progn attemptBody) (error nil))

(ignore-errors (+ 1 "nope")) ;; ⇒ nil
```


## Types & Overloading

Since Lisp is dynamically typed, a variable can have any kind of data, possibly different kinds of data at different times in running a program. We can use `type-of` to get the type of a given value; suffixing that with `p` gives the associated predicate; e.g., `function ↦ functionp`.

```emacs-lisp
;; Difficult to maintain as more types are added.
(defun sad-add (a b)
  (if (and (numberp a) (numberp b))
      (+ a b)
      (format "%s + %s" a b))
)

(sad-add 2 3)       ;; ⇒ 5
(sad-add 'nice "3") ;; ⇒ "nice + 3"

;; Better: Separation of concerns.
;;
(cl-defmethod add ((a number) (b number)) (+ a b))      ;; number types
(cl-defmethod add ((a t) (b t)) (format "%s + %s" a b)) ;; catchall types

(add 2 3)       ;; ⇒ 5
(add 'nice "3") ;; ⇒ "nice + 3"
```

While list specific functions like `car` and `mapcar` may be more efficient than generic functions, which require extra type checking, the generic ones are easier to remember. The following generic functions work on lists, arrays, and strings:

-   `seq-find`, gets the first element satisfying a predicate.
-   `seq-filter`, gets all of them; and `seq-remove`, the others.
-   `seq-count`, finds how many elements satisfy a predicate.
-   `seq-position`, finds the index of a given element.
-   `seq-some`, checks if any element satisfies a given predicate.
-   `seq-every-p`, checks if every element satisfies the given predicate.
-   `seq-reduce`, takes a binary operation, a sequence, and a starting value, and mimics a for-loop; e.g., `(seq-reduce #'+ '(1 2 3) 0)` is 6.
-   `seq-map`, is like `mapcar`; `seq-subseq`, yields the elements between two indices.
-   `length` and `sort`; the latter takes a sequence, then an ordering relation.

[dash](https://github.com/magnars/dash.el) is a modern list library for Emacs that uses Haskell-like names for list operations ;-) Likewise, [s](https://github.com/magnars/s.el) is a useful Emacs string manipulation library.

In-fact, we can [write Emacs extensions using Haskell directly](https://github.com/knupfer/haskell-emacs).


## Macros

Macros let us add new syntax, like `let1` for single lets:

<div style="column-count: 2; column-rule: 1px solid black;">

```emacs-lisp
;; Noisy parens!
(let ((x "5")) (message x))

;; Better.
(let1 x "5" (message x))

;; How?
(defmacro let1 (var val &rest body)
 `(let ((,var ,val)) ,@body))

;; What does it look like?
(macroexpand
  '(let1 x "5" (message x)))
;; ⇒ (let ((x "5")) (message x))
```

```emacs-lisp
;; No progn; (first x y z) ≈ x
(defmacro first (&rest body)
 (car `,@body))

;; Need to use “progn”!
(defmacro not-first (&rest body)
 `(progn ,@(cdr `,@body)))

(macroexpand '(not-first x y z))
;; `,@body       ⇒ (x y z)
;; (cdr `,@body) ⇒ (y z)
;; `(progn ,@(cdr `,@body))
;;        ⇒ (progn y z)
```

</div>

1.  Certain problems are elegantly solved by specific language constructs; e.g., list operations are generally best defined by pattern matching.

2.  Macros let us *make* the best way to solve a problem when our language does not give it to us.

3.  Macro expansion happens before runtime, function execution, and so the arguments passed to a macro will contain raw source code.
    
    [Backquotes](http://www.lispworks.com/documentation/HyperSpec/Body/02_df.htm) let us use the comma to cause the actual variable *names* and *values* to be used &ndash;e.g., `x` is a ‘meta-variable’ and its value, `,x`, refers to a real variable or value.
    
    The `&rest` marker allows us to have multiple statements at the end of the macro: The macro expander provides all remaining expressions in the macro as a list, the contents of which may be inserted in place, not as a list, using the [ `,@` splice comma](https://www.gnu.org/software/emacs/manual/html_node/elisp/Backquote.html) &ndash;we need to ensure there's a `progn`.
    
    Use list elements in-place:
    
    |                                                         |
    |-------------------------------------------------------- |
    | `` `(pre ,@(list s₀ ⋯ sₙ) post) ≈ `(pre s₀ ⋯ sₙ post) `` |

-   `macroexpand` takes *code* and expands any macros in it. It's useful in debugging macros. The above ‘equations’ can be checked by running `macroexpand`; e.g., `(when c s₀ ⋯ sₙ) ≈ (if c (progn s₀ ⋯ sₙ) nil)` holds since:
    
    ```elisp
    (macroexpand '(when c s₀ ⋯ sₙ)) ;; ⇒ (if c (progn s₀ ⋯ sₙ))
    ```

-   If `var` is an argument to a macro where `,var` occurs multiple times, then since arguments to macros are raw source code, each occurrence of `,var` is an execution of the code referenced by `var`.
    
    Avoid such repeated execution by using a `let` to capture the result, call it `res`, once and use the `res` in each use site.
    
    Now we've made use of the name `res` and our users cannot use that name correctly. Avoid such *unintended* capture by using `gensym` to provide us with a globally unique name which is bound to a variable, say `r`, then we bind the result of executing `var` to the fresh name `,r`.
    
    Whence: `` `(⋯,var⋯,var⋯) `` ``⇒ (let ((r (gensym))) `(let ((,r ,var)) ⋯,r⋯,r⋯))``.
    
    Note that the name `r` is outside the backquote; it is part of code that is run at macro expansion time, not runtime. The value of the final `let` is then the backquoted matter, which makes *no* reference to `r`, but instead makes use of the name it refers to, `,r`. Neato!
    
    Ex., remove repeated execution from ``(defmacro twice (var) `(list ,var ,var))``.

-   Test that you don't have accidental repeated execution by passing in an `insert` statement and see how many times insertions are made.

-   Macros that *intentionally* use variable capture as a feature, rather than a bug, to provide names available in the macro body are called ‘anaphoric macros’.
    
    E.g., `(split list no yes)` provides the names `head, tail` in the `yes` body to refer to the head and tail of the given `list`, say via a `let`, but not so in the `no` argument for when `list` is empty. Whence, elegant pattern matching on lists.
    
    Exercise: Define `split`.


## `read` and `print`

‘Reading’ means parsing an expression in textual form and producing a lisp object. E.g., this is a way to load a lisp file. ‘Printing’ a lisp object means producing a textual representation. These operations, in lisp, are mostly inverse.

The `read-from-string` command works just like the `read` command, but lets us read a lisp object from a string instead of directly from the console.

```emacs-lisp
(defun sum-two ()
  (let (fst snd)
    (setq fst (read))
    (setq snd (read))
    (+ (eval fst) (eval snd))
  )
)

;; Run (sum-two) with inputs (+ 1 2) and (* 3 4)  ;-)
```

Lisp makes writing a REPL astonishingly easy: “Loop as follows: Print the result of evaluating what is read at the prompt.”

```emacs-lisp
(cl-loop (print (eval (read))))  ;; Beautiful ♥‿♥
```

-   `cl-loop` merely loops forever.

The `print` and `read` commands work on all kinds of data, such as lists of data structures. Hence, we must use quotes if we want to read a string rather than a symbol, for example.

A major problem with this REPL is that `eval` executes any, potentially malicious, Lisp command entered by the user. Ideally one checks the read lisp object is safe &mdash;say, it is one of some allowable commands&mdash; and only then evaluates it.

---

All three are made from [`CheatSheet.org`](CheatSheet.org), by way of
[`ox-cheat-sheet`](https://github.com/alhassy/ox-cheat-sheet), with which you can make your own sheets.
Found a mistake? [Tell us](https://github.com/alhassy/elisp-cheat-sheet/issues)!
