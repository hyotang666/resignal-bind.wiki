# RESIGNAL-BIND
## Description:

capturing condition.

Then resignaling another condition.

```lisp
#?(resignal-bind((error()'program-error))
    (error 'error))
:signals program-error
```

#### NOTE!

Just SIGNALING condition become invoking debugger.

```lisp
#?(with-output-to-string(*error-output*)
    (resignal-bind((warning()'warning))
      (signal 'warning)))
:satisfies #`(& (stringp $result)
		(< 0 (length $result)))
, :ignore-signals warning
```

Purpose is making better error message.

```lisp
#?(handler-case(resignal-bind((error()'simple-error
				    :format-control "foo"))
		 (error "bar"))
    (error(c)(princ c)))
:outputs "foo"
```

it is invalid that downgrade error to warning,

but upgrade warning to error.

```lisp
#?(resignal-bind((error()'warning))
    (error 'error))
:invokes-debugger warning
, :ignore-signals warning
```

same with CL:HANDLER-BIND, without signaling, nothing to do.

```lisp
#?(resignal-bind((error()'simple-error :format-control "why?"))
    (+ 1 2))
=> 3
```

same with CL:HANDLER-BIND, no binds is valid form.

```lisp
#?(resignal-bind()(+ 1 2))
=> 3
```

same with CL:HANDLER-BIND, compound type specifier is valid.

```lisp
#?(resignal-bind(((not arithmetic-error)()'program-error))
     (/ 1 (parse-integer "0")))
:signals arithmetic-error
, :lazy t
```

like CL:HANDLER-CASE's clause,

we can access captured condition when var is specified.

```lisp
#?(handler-case(resignal-bind((error(c)'simple-error
				   :format-control(concatenate 'string
							       (simple-condition-format-control c)
							       " added string")))
		 (error "error"))
    (error(c)(princ c)))
:outputs "error added string"
```

Resignal-bind support status inheritance.

When new condition has same slot with old condition,

such value is inherited unless specified explicitly.

```lisp
#?(handler-case(resignal-bind((error()'simple-error
				:format-arguments'(1 2)))
		 (error "~S-~S":a :b))
    (error(c)(princ c)))
:outputs "1-2"
```

in this case, format-control is inherited.

But format-arguments is superseded.

