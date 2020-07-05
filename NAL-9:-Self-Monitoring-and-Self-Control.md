**[This page is under construction]**

### Believe
```(^believe,{SELF},<cat --> animal>,FALSE)!
10
//outputMustContain('<cat --> animal>. :!0: %0.00;0.90%')
```

### Doubt
```<a --> b>. %1.00;0.90%
(^doubt,{SELF},<a --> b>)! %1.00;0.90%
<a --> b>?
1
//outputMustContain('<a --> b>. %1.00;0.45%')
```

### Evaluate
