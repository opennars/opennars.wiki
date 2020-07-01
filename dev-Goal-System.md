A Goal-System here refers to a *conceptual* component of an implementation that manages and derives goals.<br />
It has to have some way to store and retrieve goals for derivation and decision making.<br />
<br />
Goals from the Goal-System have to be selected for derivation of new goals by an attention mechanism. This is done in each work cycle which is spent for the processing of goals.<br />
<br />
The implementation of a goal system is just constrained by AIKR. A system can only store a fixed amount of goals.<br />
Derivation of goals can take only a relatively short amount of time up to a maximal amount of time.
# rules
A goal System must implement the following rules:

## operation deduction (forward)
> (&/,a,op())!<br/>
> event a.<br/>
> |- ded<br/>
> event op()!<br/>

is used for deriving ops for goal driven behaviour
## goal deduction (backward)
> a!<br/>
> (&/, x, y) =/> a.<br/>
> |- ded<br/>
> (&/, x, y)!<br/>

Note: ded must be {f1f2, f1*c1*c2}, because neg goals and impl with freq=0 shouldn't lead to strong goal<br/>

## structural deducation (forward/backward)
> (&/, a, b)!<br/>
> |- structural ded, desire ded<br/>
> a! <br/>

is used to derive goals
## revision