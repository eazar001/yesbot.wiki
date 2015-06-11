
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

<eazar001> oh yea 
<eazar001> ?search library(predicate_options)
<yesbot> predicate_options.pl -- Access and analyse predicate options
<yesbot> http://www.swi-prolog.org/pldoc/doc/swi/library/predicate_options.pl
<eazar001> that should definitely go under protips ^
<eazar001> so people don't "roll their own"
<eazar001> it also goes hand in hand with library(errors) too.
<eazar001> i'll mark that one later.
