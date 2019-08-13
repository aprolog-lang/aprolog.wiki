# Introduction

Answer substitutions from queries or checks can be saved to a file.  This is currently supported in an ad hoc way sufficient to export &alpha;Prolog answer substitutions to other (Prolog-based) tools, for example to perform abduction to try to find explanations for check failures.

# How to do it

Prefix a `#check` or `#query` directive with `#save_to_file` as follows:

```
#save_to_file "foo.pl" "no_backtrack"
#check "tc_pres" 5 : tc([],E,T), step(E,E') => tc([],E',T).
```

Note that there is no punctuation at the end of the first line; the above two lines are all parsed as one directive, with the `#save_to_file` component modifying the behavior of the `#check`. 

This will result in the first (if any) answer substitution being printed to a file.

If you want all the answer substitutions (and believe there will only be finitely many of them) do 

```
#save_to_file "foo.pl" "backtrack"
#check "tc_pres" 5 : tc([],E,T), step(E,E') => tc([],E',T).
```

(The `backtrack` and `no_backtrack` options are likely to be replaced with numeric bounds on number of solutions in the near future.)

Finally, saving is not restricted to `#check` directives; you can use them with any ordinary &alpha;Prolog declaration/directive and they will cause one / all answer substitutions produced during processing of the declaration/directive.  However the only directives that actually produce answer substitutions are `#check`, `#validate`, `#invalidate`, and `#query` (or the equivalent `?G` notation for queries).  Thus, `#save_to_file` is currently allowed in places where it will have no effect.

