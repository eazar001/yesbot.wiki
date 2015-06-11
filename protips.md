
<ttmrichter> Incidentally, I think the forall/2 source code is one of my favourite pieces of Prolog ever.
<eazar001> ahh yes the double not
<eazar001> force all true to be false then invert that =]

1 ?- listing(forall/2).
:- meta_predicate forall(0,0).

forall(A, B) :-
        \+ ( call(A),
             \+ call(B)
           ).

true.
================================


