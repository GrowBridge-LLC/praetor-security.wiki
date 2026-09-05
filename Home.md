# PRAETOR

PRAETOR is a static, multi-engine security scanner. It reads code and reports what it finds — it never
executes, imports, installs, or builds the code it scans.

🔴 **[Where We Are](Where-We-Are)** — the honest status page: what works, what
ships inert, what is blocked on whom, and the three different percentages that
disagree on purpose. Read it before any other page if you are deciding anything.

**Start here:**
- New to PRAETOR? Read [Purpose and Scope](Purpose-and-Scope), then [Operating PRAETOR](Operating-PRAETOR) to run your first scan.
- Want to know what makes it different? Read [Attack Chains and the Capability Profile](Attack-Chains-and-Capability-Profile).
- Scanning a model checkpoint? Read [Model Scanning](Model-Scanning).
- Contributing code? Read [Architecture](Architecture) and [Repository Layout](Repository-Layout) first.
- Evaluating whether to trust a "clean" result? Read [Security and Limits](Security-and-Limits) — it is not optional reading.
- Looking for a specific task? See [Runbooks](Runbooks).
- Licence questions? See [License](License).

**The one invariant that matters most:** PRAETOR never executes, imports, installs, or builds the code it
scans. This has been violated once, by accident, and fixed; a dedicated test now asserts it behaviourally
on every change. See [Security and Limits](Security-and-Limits).

**The second rule, which people find harder:** a clean scan means *nothing matched these rules*, never
*this code is safe*. PRAETOR's output vocabulary is built to make that difficult to forget — a capability
reads `present` or `none`, never `safe`, and every coverage cap reports itself.
