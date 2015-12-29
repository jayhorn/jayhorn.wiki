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
 
### Alarms from finally blocks

Exception handling is the most frequent source of false alarms. First, finally blocks in the source code get copied to several locations in the byte code. That is, if we find an inconsistency in the bytecode we have to check if there is another copy of that code that is not inconsistent and suppress the alarm accordingly. Secondly, some exception handling code generates unreachable bytecode (depending on the compiler). Here is an example:

    public void finallyTest(Object o) {
      try (FileReader fileRead = new FileReader("");){
        fileRead.ready();					
      } catch (Throwable e) {  }
    }

The procedure above is a simple try-with-resources that should not have any inconsistencies. However, if we look at the jimple code, we find the following:

       java.lang.Object r1;
       java.lang.Throwable r2, r3, $r5, $r6, $r7, $r8, $r9, r11, r12;
       java.io.FileReader $r4, r10;
       java.lang.NullPointerException r13;
       r1 := @parameter0: java.lang.Object;
     label01:
       $r4 = new java.io.FileReader;
       specialinvoke $r4.<java.io.FileReader: void <init>(java.lang.String)>("");
       r10 = $r4;
     label02:
       virtualinvoke r10.<java.io.FileReader: boolean ready()>();
     label03:
       if r10 == null goto label16;
       if null == null goto label07;
     ...

Here, the conditional in the last line (null == null) has introduced an inconsistency that has no matching inconsistency in the source code.

 
