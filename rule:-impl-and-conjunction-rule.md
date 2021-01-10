1.Premises:

    (tim --> cat).
    ((&&,($1 --> cat),($1 --> [orange])) ==>  ($1 <-> garfield)).

5.Rule:

     (S --> M), ((&&,($1 --> M),A_1..n) ==> B), substitute($1,S) |- ((&&,A_1..n) ==> B)

8.Match Process:


9.P:={}, Q:={}

11.MATCH Step1:


12.Unify (S --> M) with (tim --> cat) under P


13.=> P={S -> tim, M -> cat}

15.MATCH Step2: 


16.Unify ((&&,($1 --> M),A_1..n) ==> B) with ((&&,($1 --> cat),($1 --> [orange])) ==>  ($1 <-> garfield)) under P


17.=> P={S -> tim, M -> cat, A_1 -> ($1 --> [orange]), B -> ($1 <-> garfield)}

19.MATCH Step3:


20.Satisfy substitute($1,S) by applying the subsitutions in M to substitute($1,S) leading to substitute($1,tim),


21.this described substitution is now added to the substitution set Q:


22.=> Q={$1 -> S}

24."Construction of Conclusion" Step4:


25.The match process is finished, and was satisfyable, now lets build the conclusion


26.by applying at first the substitutions in P to the conclusion ((&&,A_1..n) ==> B) specified by the rule


27.leading to:


28.(($1 --> [orange]) ==> ($1 <-> garfield))


29. 


30.now finally we apply Q to this result and get:


31.((tim --> [orange]) ==> (tim <-> garfield))