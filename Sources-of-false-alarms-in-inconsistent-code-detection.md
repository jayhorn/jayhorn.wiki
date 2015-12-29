## False alarms in inconsistent code detection (for bytecode)
While, in general, inconsistent code detection does not produce false alarms, it does find inconsistencies
in Java byte code that cannot be mapped back to inconsistencies in Java source code. We have several checks
in the code to detect these cases and suppress alarms accordingly, however, sometimes one of these alarms 
slips through. This page is supposed to give a better understanding of where these alarms come from.

### Alarms from conjunctions and loops

The following Java program has no visible inconsistency:

    public void conjunctionAlarm(Stack<Object> w) {
      while (w != null && !w.isEmpty()) {
        w.pop();
      }
    }

The jimple code for this procedure looks as follows: 

      java.util.Stack r1;
      boolean $z0;
      r1 := @parameter0: java.util.Stack;
    label1:
      if r1 == null goto label2;
      $z0 = virtualinvoke r1.<java.util.Stack: boolean isEmpty()>();
      if $z0 != 0 goto label2;
      virtualinvoke r1.<java.util.Stack: java.lang.Object pop()>();
      goto label1;
    label2:
       return;

As we can see, the conjunction of the loop condition got broken up into two if-statements. 
Now, when we abstract the loop (TODO add reference) we obtain a sequence of statement like
the following:
    
    r1 = non-deterministic value
    if r1 == null goto label2;
    $z0 = virtualinvoke r1.<java.util.Stack: boolean isEmpty()>();
    if $z0 != 0 goto label2;
    virtualinvoke r1.<java.util.Stack: java.lang.Object pop()>();
    if r1 == null goto label2;

Here, we can see that the check in the last line (r1==null) has introduced an inconsistency
with the fact that we have de-referenced r1 in the line before (by calling pop).
 

