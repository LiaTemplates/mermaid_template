<!--

author:   André Dietrich
email:    LiaScript@web.de
version:  0.2.1
language: en
narrator: US English Female

script:   https://cdn.jsdelivr.net/npm/mermaid@12.4.1/dist/mermaid.min.js


@onload
// suppressErrorRendering: otherwise mermaid appends an error SVG to the page body
mermaid.initialize({ startOnLoad: false, suppressErrorRendering: true });

// dark mode and the (always black) terminal of @mermaid_eval: invert the diagrams via CSS,
// so they switch live and stay readable with any mermaid theme
// (injected from JS, because @style is not shared with importing courses)
const style = document.createElement("style");
style.textContent = `
  :root.lia-variant-dark svg[id^="graphDiv"],
  .lia-code-terminal svg[id^="graphDiv"] { filter: invert(1) hue-rotate(180deg); }
  :root.lia-variant-dark output:has(svg[id^="graphDiv"]) { background: transparent !important; }
`;
document.head.appendChild(style);
@end

@mermaid: @mermaid_(@uid,```@0```)

@mermaid_
<script run-once="true" modify="false" style="display:block; background: white">
async function draw () {
  try {
    const { svg } = await mermaid.render('graphDiv_@0', `@'1`);
    send.lia("HTML: " + svg);
  } catch (e) {
    const pre = document.createElement("pre");  // textContent escapes the message
    pre.style.color = "red";
    pre.textContent = e.message;
    send.lia("HTML: " + pre.outerHTML);
  }
  send.lia("LIA: stop");
};

draw()
"LIA: wait"
</script>
@end

@mermaid_eval: @mermaid_eval_(@uid)

@mermaid_eval_
<script>
async function draw () {
  try {
    const { svg } = await mermaid.render('graphDiv_@0', `@'input`);
    console.html(svg);
  } catch (e) {
    console.error(e.message);
  }
  send.lia("LIA: stop");
};

draw()
"LIA: wait"
</script>
@end

-->

# mermaid_template


                               --{{0}}--
This is a simple template for including [mermaidJS](https://github.com/knsv/mermaid)
graphs into LiaScript.

* See the mermaid docs [here...](https://mermaid.js.org/)
* See the Github version of this document [here...](https://github.com/LiaTemplates/mermaid_template)
* See the LiaScript version of this document [here...](https://liascript.github.io/course/?https://raw.githubusercontent.com/LiaTemplates/mermaid_template/master/README.md)

To use these macros within your document, simply import it into LiaScript via:

Which will be updated and might come with breaking changes:

`import: https://raw.githubusercontent.com/LiaTemplates/mermaid_template/master/README.md`

or use this specific version and you course will be stable:

`import: https://raw.githubusercontent.com/LiaTemplates/mermaid_template/0.2.1/README.md`


__Overview:__

1. Use plain LiaScript-HTML
2. Use the inline Macro to generate graphs `@mermaid`
3. Use the Block-Macro notation `@mermaid`
4. Dynamically generate graphs `@mermaid_eval`
5. Examples of typical diagram types

## Plain - HTML

                              --{{0}}--
If you are on github, you should see some odd looking code here, in contrast to
LiaScript which tries to execute also JavaScript code.

<script style="display: block; background: white" run-once="true" modify="false">

const graphDefinition = `journey
    title My working day
    section Go to work
      Make tea: 5: Me
      Go upstairs: 3: Me
      Do work: 1: Me, Cat
    section Go home
      Go downstairs: 5: Me
      Sit down: 5: Me`;

async function draw () {
    const { svg } = await mermaid.render('graphDiv', graphDefinition);
    send.lia("HTML: "+svg);
    send.lia("LIA: stop")
};

draw()
"LIA: wait"
</script>


## Inline

                              --{{0}}--
To simplify the usage of JavaScript libraries, LiaScript allows to define
macros, which allow to inject code during the parsing process. The following
macro, generates exactly the same graph as the previous example.

@mermaid(```flowchart LR
id1(This is the text in the box)```)


## Code-Block

                              --{{0}}--
For more complex examples you can also use the block-code notation, that results
in a nicely rendered code on github, but on LiaScript it is converted to a graph.

```mermaid @mermaid
graph TD
  A-->B
  A-->C
  B-->D
  D-->A
```

```mermaid @mermaid
flowchart TB
    classDef someclass fill:#f96;
    A[Concrete] --> B
    A:::someclass --> C
    C[Language] --> V[Words]
    C --> W[Interaction]
    V --> I[Etymology]
    I --> AD[com lat. = together]
    AD:::someclass --> AK
    I --> AE(cretus lat. = grown)
    AE:::someclass --> AK[grown together]
    AK:::someclass
    
    V --> J[Collocations]
    J --> I
    J --> reinforced:::someclass 
    P --> R[Processes]
    R --> AK
    R --> AP[Inputs & Outputs]
    W --> P[Describing]
    J --> P
    W --> Q[Discussing]
    Q --> AG[Argumentation]
    AG --> AP
    AP --> S[Presentations]
    AP --> AQ[Texts]
    AQ <--> AR[Concept maps]
    S --> AI
    S <--> AR
    
    B[Subject] --> D[Composition]
    D --> N[Aggregate]:::someclass 
    D --> O[Cement]:::someclass 
    B --> E[Production]
    E --> L[Mixing]:::someclass 
    E --> M[Curing]:::someclass 
    B --> F[Structure]
    F --> AA[Homogeneity]:::someclass 
    F --> AB[Porosity]:::someclass 
    B --> G[Properties]
    G --> X[high compressive strength]:::someclass 
    G --> Y[Water resistant]:::someclass 
    B --> H[Applications]
    H --> Z[Dams]:::someclass 
    H --> AC[Furnaces]:::someclass 
    D --> E
    E --> F
    F --> G
    G --> H
    B --> AH
    H --> AH[Impacts]
    AH --> AJ[Economic]:::someclass    
    AH --> AI[Environmental]:::someclass 
    X --> Z
    Y --> Z
```

---

## Interactive

                              --{{0}}--
If you want to have an editable version of mermaid graphs, use the following
example. Simply double-click on the code to edit it and execute it by clicking
on the play-button.

```mermaid
sequenceDiagram
    Alice->>+John: Hello John, how are you?
    Alice->>+John: John, can you hear me?
    John-->>-Alice: Hi Alice, I can hear you!
    John-->>-Alice: I feel great!
```
@mermaid_eval


## Examples

                              --{{0}}--
Mermaid supports many diagram types. The following slides show the most
common ones. Copy a block into your course and adapt it, all of them work with
`@mermaid` as well as with `@mermaid_eval`. More examples can be found in the
[mermaid docs](https://mermaid.js.org/intro/).

### Flowchart

```mermaid @mermaid
flowchart LR
    Start([Start]) --> Input[/Read number n/]
    Input --> Check{n > 0?}
    Check -- yes --> Pos[Print positive]
    Check -- no --> Neg[Print not positive]
    Pos --> End([End])
    Neg --> End
```

### Sequence Diagram

```mermaid @mermaid
sequenceDiagram
    actor Student
    participant Browser
    participant Server
    Student->>Browser: open course
    Browser->>Server: GET README.md
    Server-->>Browser: Markdown
    Note right of Browser: LiaScript renders<br/>the course
    Browser-->>Student: slides
```

### Class Diagram

```mermaid @mermaid
classDiagram
    class Animal {
        +String name
        +int age
        +makeSound() void
    }
    class Dog {
        +fetch() void
    }
    class Cat {
        +climb() void
    }
    Animal <|-- Dog
    Animal <|-- Cat
```

### State Diagram

```mermaid @mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Running : start
    Running --> Paused : pause
    Paused --> Running : resume
    Running --> Idle : stop
    Running --> [*] : done
```

### Entity Relationship

```mermaid @mermaid
erDiagram
    STUDENT ||--o{ ENROLLMENT : has
    COURSE ||--o{ ENROLLMENT : includes
    STUDENT {
        int id PK
        string name
    }
    COURSE {
        int id PK
        string title
    }
    ENROLLMENT {
        int student_id FK
        int course_id FK
        date since
    }
```

### Gantt Chart

```mermaid @mermaid
gantt
    title Course project
    dateFormat YYYY-MM-DD
    axisFormat %d.%m.
    tickInterval 1week
    section Planning
        Topic selection   :a1, 2025-03-01, 7d
        Outline           :a2, after a1, 5d
    section Writing
        Draft             :b1, after a2, 14d
        Review            :b2, after b1, 7d
    section Release
        Publish           :milestone, after b2, 0d
```

### Pie Chart

```mermaid @mermaid
pie title Time spent learning
    "Reading" : 40
    "Exercises" : 35
    "Videos" : 15
    "Discussion" : 10
```

### Mindmap

```mermaid @mermaid
mindmap
  root((LiaScript))
    Markdown
      Quizzes
      Animations
    Code
      Execution
      Templates
    Export
      SCORM
      PDF
```

### Timeline

```mermaid @mermaid
timeline
    title History of the Web
    1991 : First website
    1995 : JavaScript
    2008 : HTML5 draft
    2015 : ES6
```

### Git Graph

```mermaid @mermaid
gitGraph
    commit
    branch feature
    checkout feature
    commit
    commit
    checkout main
    commit
    merge feature
    commit
```

### Kanban

```mermaid @mermaid
kanban
  todo[Todo]
    t1[Write slides]
    t2[Add quiz]
  doing[In progress]
    d1[Record narration]
  done[Done]
    f1[Choose topic]
```
