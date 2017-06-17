# CL
## Description:

### CL:SIGNAL

do only signaling.

```lisp
#?(signal 'warning)
:signals warning
```

```lisp
#?(signal 'error)
:signals error
```

### Condition handler

When handler is found call it.

```lisp
#?(handler-bind((warning(lambda(c)
			  (print(type-of c)))))
    (signal 'warning))
:outputs "
WARNING "
, :ignore-signals warning
```

When control flow is not changed, nested some handlers are called.

```lisp
#?(handler-bind((warning(lambda(c)
			  (declare(ignore c))
			  (princ :outer))))
    (handler-bind((warning(lambda(c)
			    (declare(ignore c))
			    (princ :inner))))
      (signal 'warning)))
:outputs "INNEROUTER"
, :ignore-signals warning
```

### CL:WARN

searches handler then print message on `*ERROR-OUTPUT*` then return nil.

```lisp
#?(warn 'warning)
:signals warning
```

does not invoke debugger.

```lisp
#?(warn "foo")
:invokes-debugger NOT
, :ignore-signals warning
```

```lisp
#?(with-output-to-string(*error-output*)
     (warn "foo"))
:satisfies #`(& (stringp $result)
		(< 0 (length $result)))
,:ignore-signals warning
```

#### NOTE!

code below is causes TYPE-ERROR.

Because CL:WARN accept only subtype of WARNING.

```lisp
#?(warn 'program-error)
:signals type-error
```

```lisp
#?(warn 'condition)
:signals type-error
```

### CL:ERROR

searches handler then invoke debugger.

```lisp
#?(error 'error)
:signals error
```

#### NOTE!

code below is signalling WARNING, then invoke debugger.

```lisp
#?(error 'warning)
:signals warning
```

```lisp
#?(error 'warning)
:invokes-debugger warning
```

