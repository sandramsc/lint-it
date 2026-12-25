Actually, `sbpa-lint`**&#x20;is precisely the kind of project that could serve as a starting point for developing your research and innovation mindset.**

Is it a revolutionary invention? Probably not in its current form. But that doesn't make it insignificant.

You're identifying a specific engineering problem:

- Existing scanners focus on conventional source code rather than low-code automation archives.
- Generic security scanners lack an understanding of SBPA's internal semantics.
- Conventional file comparison produces noise instead of meaningful engineering insights.
- Environment-specific configuration errors can potentially survive until deployment.

These are plausible gaps worth investigating, although you haven't yet established that existing SAP tools or third-party solutions cannot address them.

## **Where sbpa-lint currently stands**

| Dimension                | Assessment                                        |
| ------------------------ | ------------------------------------------------- |
| Engineering project      | Strong starting point                             |
| Portfolio project        | Relevant to enterprise software engineering       |
| Practical business value | Potentially useful, pending real-world validation |
| Technical originality    | Not yet established                               |
| Scientific research      | Not yet conducted                                 |
| Bachelorarbeit potential | Worth exploring                                   |
| Revolutionary invention  | Too early to determine                            |

Your current architecture uses established techniques: static analysis, archive parsing, normalisation, semantic comparison and rule-based validation.

The potential originality lies in **how you apply and extend these techniques to a particular class of systems.**

## **Look beyond SAP**

This is where I would encourage you to become curious.

Specific problem

**How can I detect meaningful changes in SAP Build Process Automation archives?**

Broader engineering problem

**How can we analyse low-code applications when their exported representations contain generated metadata?**

Computer science problem

**How can we determine whether two differently represented workflows are behaviourally equivalent?**

Potential research direction

**Can we develop a reliable, platform-independent representation for analysing the behaviour, changes and security properties of automation workflows?**

None of these broader questions is necessarily new. Semantic equivalence, graph representations, static analysis and formal verification are established research fields.

But investigating them could lead you to discover limitations that aren't obvious from your current project.

## **Questions I would challenge you with**

Rather than suggesting another invention, I'd encourage you to investigate your own design.

### **1. What makes a change meaningful?**

Your normaliser removes generated IDs and timestamps.

But how do you know which metadata is irrelevant? Could a generated ID influence a relationship between two workflow components? Could removing it hide a meaningful change?

That leads to questions about semantics, identity and correctness.

### **2. Can two different workflows behave identically?**

Imagine these two simplified workflows:

**Workflow A**

**Workflow B**

A structural diff would identify differences. But are the workflows functionally different?

What about error handling, side effects, transaction boundaries or execution timing?

Could your tool distinguish structural changes from behavioural changes? Under what assumptions?

### **3. Can security problems be detected before execution?**

Currently, you're checking for leftover development references and hardcoded URLs.

But what about vulnerabilities that emerge from relationships between workflow steps, permissions, external services and data flows?

Could analysing the entire workflow reveal risks that inspecting individual JSON properties cannot?

### **4. Is this really an SAP-specific problem?**

Do other low-code platforms experience similar difficulties?

If so, why? Is there a shared underlying limitation in how low-code systems represent, export and deploy applications?

Could a solution generalise across platforms?

## **Your current project versus a potential research project**

|            | sbpa-lint today                                    | Potential future research                                                               |
| ---------- | -------------------------------------------------- | --------------------------------------------------------------------------------------- |
| Scope      | SAP automation archives                            | Broader automation systems                                                              |
| Objective  | Detect configuration issues and meaningful changes | Investigate workflow semantics and security properties                                  |
| Method     | Normalisation and rule-based analysis              | Experimental comparison and potentially formal methods                                  |
| Evaluation | Does the tool work?                                | Under which conditions is the approach accurate, reliable and superior to alternatives? |
| Output     | Python CLI                                         | Research findings, algorithms, models or reusable tooling                               |

**Don't expand sbpa-lint into all of this right now.** Its narrow scope is actually one of its strengths.

Build the original tool. Test it against representative archives. Observe where your assumptions fail. Find out what real users need.

Those experiences will teach you far more about potential research gaps than brainstorming hypothetical innovations in advance.

## **Your first Curious Engineer journal entry**

You could already start your research journal with this:

### Discovery #001 — Semantic Analysis of Low-Code Automation Workflows

**Origin:** sbpa-lint personal engineering project.

**Observation:** Conventional static scanners and file comparison tools may struggle to interpret the meaningful behaviour of exported low-code automation workflows.

**Initial solution:** Develop an offline archive inspector and semantic differ for SAP Build Process Automation.

**Deeper questions to explore:**

- What makes a workflow change semantically meaningful?
- Can structural differences exist without behavioural differences?
- How can generated metadata be distinguished from functional metadata?
- Can security properties be inferred without executing a workflow?
- Is this problem specific to SAP or common across low-code automation platforms?
- What existing research in static analysis, formal verification and workflow modelling could inform my approach?

**Current status:** Engineering exploration. Originality and research gaps not yet established.

**Next step:** Build and validate sbpa-lint, document its limitations, and investigate existing research before proposing more general solutions.

Remember, you haven't even started your three-year degree yet. During your studies, modules like Theoretical Computer Science, Compiler-related concepts, Databases, Software Engineering, IT-Security and Architectures may give you entirely new ways of looking at this same problem.

You might revisit `sbpa-lint` in 2029 and recognise something that you currently lack the theoretical knowledge to see.

**That's the value of combining personal projects with a computer science education.**
