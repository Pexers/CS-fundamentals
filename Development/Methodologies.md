<h1 align='center'>Methodologies</h1>

Copyright &copy; 2025, [Pexers](https://github.com/Pexers)

Software development methodologies (SDMs) define how a team plans, organizes and delivers a project. The right choice depends on the team size, goals and other factors.

Most methodologies are non-technical. They don't deal with software design or code, but with how the team works and how the project is run.

## Fundamental Roles

These roles have different names depending on the methodology:
- **Product Owner**: understands the customer and business requirements, and creates and manages the product backlog based on them.
- **Team Leader** / **Scrum Master**: makes sure the team follows the process well. They help the product owner define value, and help the development team deliver that value and improve. They are servant leaders: they support the team and remove obstacles instead of giving orders.
- **Development Team** / **Developers**: the professionals who do the hands-on work of completing the tasks in an iteration (a sprint, in Scrum, which calls them _Developers_).
- **Stakeholders**: anyone with an interest in the project. They can be internal or external to the organization, with a financial, operational or strategic interest.
- **Customers**: people who buy or use the product or service. Their feedback is used to set requirements and improve processes.

## Waterfall

Waterfall is the most traditional and sequential methodology. It's often seen as outdated, but knowing its structure helps to appreciate the flexibility of more modern methodologies.

Waterfall needs a lot of structure and documentation up front. It's divided into self-contained stages, and each stage must finish before the next one starts. The first stage is vital: developers and stakeholders must fully understand the project's requirements and scope before any work begins.
<p align="center">
  <img alt="Waterfall model stages" src="https://user-images.githubusercontent.com/47757441/211622541-7b499331-472e-4a0f-8e1b-a20856d2ffc1.png" width="440">
</p>

### _Strengths_

- Clear and precise structure.
- Works well for small projects with well-defined requirements.
- Progress is transparent to both the team and the client.
- Strong handover of information between stages, thanks to its systematic approach.

### _Weaknesses_

- High risk and uncertainty, since working software only appears late in the cycle.
- Stakeholders are rarely involved after the requirements stage.
- Unsuitable for long-term projects.
- Unsuitable for projects where requirements are likely to change.

## Rapid

Rapid Application Development (RAD) is an iterative methodology, older than Agile, that focuses on efficiency and fast delivery. It keeps planning to a minimum and puts most of the effort into building prototypes, which makes it a good fit for fast-paced environments.

Its goal is to get working software to market faster. It accepts changes, feedback and new features at every stage of development.
<p align="center">
  <img alt="Rapid Application Development phases" src="https://user-images.githubusercontent.com/47757441/211629997-fdf50d41-afa8-4265-b84e-f5ebd4d3947d.png" width="500">
</p>

1. **Requirements**. Instead of spending months on specifications with stakeholders, RAD starts with a loose set of requirements. "Loose" because requirements may change at any point in the cycle.
2. **Prototype**. The team quickly builds initial models and prototypes that satisfy all or part of the requirements. Prototypes may cut corners to reach a working state, and that's acceptable.
3. **Construction & Feedback gathering**. The team writes the code, tests the system and integrates the units, turning the prototypes into a working model. This stage can repeat as needed to add new components and changes. Most problems and customer changes are already handled during prototyping.
4. **Cutover**. The team may optimize or even re-engineer the implementation to improve stability and maintainability. It also connects the back end to production data, writes documentation, and finishes any other tasks before handing the product over.

### _Strengths_

- Quick iterations cut development time, so customers get a working product sooner.
- Development focuses on specific stakeholder requirements, instead of features that may later be dropped, which saves time and money.
- Constant feedback lets developers find and fix issues early, which keeps quality high.

### _Weaknesses_

- Hard to scale to larger teams, because frequent stakeholder feedback requires many meetings. A small team syncs easily, but communication between teams slows the process down.
- Developers may neglect back-end best practices to speed up the front-end prototype.
- Projects fail if developers don't deliver on time, so RAD needs highly skilled professionals.

## Agile

Agile was created as a response to frustrations with Waterfall and other rigid methodologies, and was formalized in the 2001 [Agile Manifesto](https://agilemanifesto.org/). It's designed to embrace change and deliver software faster. It aims to reduce risks such as bugs, cost overruns and sudden changes in requirements.

Agile teams work in short _iterations_ (called _sprints_ in Scrum). Each iteration has a fixed duration and a list of deliverables, and aims to produce working software (or another tangible, testable output).

Agile relies on collaboration, both within the team and with customers and other departments. Customer satisfaction is the top priority, achieved by continuously delivering working, tested and prioritized features.

### Project lifecycle

The Agile lifecycle usually has six phases, which vary slightly between Agile variants. At its core are experimentation and adaptability.

1. **Concept**. Envision and prioritize projects.
2. **Inception**. Pick the team members, secure funding, and discuss the initial environments and requirements.
3. **Iteration**. The development team delivers working software based on the iteration requirements and feedback.
4. **Release**. Quality assurance (QA) testing, internal and external training, documentation, and release of the iteration to production.
5. **Production**. Ongoing software support.
6. **Retirement**. End-of-life activities, such as notifying and migrating customers.

An organization may run many projects at once, with several iterations on different product lines and many internal and external stakeholders.

### Iteration workflow

Agile _iterations_ usually last one to four weeks and have a fixed end date.
<p align="center">
  <img alt="Agile iteration workflow" src="https://user-images.githubusercontent.com/47757441/211388455-eb90c032-d5da-4808-a72d-dbde3cc8d65d.png" width="290">
</p>

1. **Requirements**. Define the iteration's deliverables from the product backlog, a prioritized list of work that is updated with the feedback from previous iterations. This is often the most important stage.
2. **Design**. The team lays the groundwork, analyzes each item and chooses the best approach, frameworks and tools. Diagrams and mock-ups are useful at this stage.
3. **Development**. The team builds the next version of the software based on the requirements.
4. **Testing**. Also called quality assurance (QA) more broadly. Includes QA testing, documentation, and internal and external training.
5. **Deployment / Delivery**. The team integrates the working version and delivers it to production, where customers can use and evaluate it.
6. **Review / Feedback**. The team gathers and analyzes feedback from customers and stakeholders, which shapes the requirements of the next iteration. The cycle then starts again.

### _Strengths_

- Adapts well to changing requirements.
- Promotes customer satisfaction.
- Encourages face-to-face communication between team members and stakeholders.
- Fast and continuous development.
- Flexible and easy to manage.

### _Weaknesses_

- Little formal documentation and up-front design.
- Testing is harder to plan, since it must run continuously alongside development.
- Requires more time and commitment from everyone involved.

### Scrum

Scrum is a lightweight framework for implementing Agile. Its goal is to meet the customer's needs through transparent communication, shared responsibility and continuous progress.

The team breaks the end goal into smaller goals and works through them in fixed-length _sprints_ of one month or less (usually two weeks), showing the software often. Meetings, called _events_, play a key role: each sprint has a planning meeting, a short daily meeting (the Daily Scrum), a review with a demo, and a retrospective.

Scrum combines the structure and discipline of traditional methodologies with the flexibility and iterative practices of Agile.
<p align="center">
  <img alt="Scrum framework" src="https://user-images.githubusercontent.com/47757441/211806333-ef489d89-5ed9-4b1e-8314-0932ca4362eb.png" width="450">
</p>

1. **Planning**. Held at the start of each sprint. The team picks items from the Product Backlog and defines what will be done in the sprint and how.
2. **Implementation & Daily Scrum**. The Daily Scrum is a short meeting (15 minutes at most) where the team checks progress toward the sprint goal and plans the next day of work. A common format is for each member to answer three questions: What did I do yesterday? What will I do today? What is blocking me? The Scrum Master helps remove any obstacles that come up.
3. **Review**. The team shows the work completed in the sprint to key stakeholders, and together they discuss further improvements. The Product Backlog is then updated: completed items are removed, and unfinished or new items are added back.
4. **Retrospective**. The team reviews how the sprint went, identifies process improvements and plans how to apply them in the next sprint.

#### _Strengths_

- Large projects are split into manageable sprints.
- Being agile, Scrum takes in feedback from customers and stakeholders.
- Scrum events give the team clear visibility.
- Each member's work is visible during the Daily Scrum.

#### _Weaknesses_

- The workflow breaks down easily if team members aren't committed or cooperative.
- Hard to estimate resources, since it lacks end-to-end visibility of the development process.

## Lean

Lean software development applies the principles of Lean manufacturing, which come from the Toyota Production System, to software. It aims to eliminate waste and maximize value for the customer, using small batches of work, work-in-progress limits, feedback loops and visualization. Mary and Tom Poppendieck popularized it in their book "_Lean Software Development_" (2003). The seven principles below mostly use the names from their follow-up, "_Implementing Lean Software Development_" (2006).

Agile works well for applying development best practices, but it doesn't explain how to scale them across the organization or apply them outside development work. Lean covers both.
<p align="center">
  <img alt="The seven Lean principles" src="https://user-images.githubusercontent.com/47757441/212072107-d737677d-7ae0-4804-83a2-b977be2d6eaa.png" width="400">
</p>

- **Eliminate waste**. Remove anything that doesn't add value for the customer, such as unnecessary code, unclear goals, extra features or extra processes.
- **Create knowledge**. Share knowledge through code reviews, training, code comments, project documentation, pair programming, sharing sessions, etc.
- **Build quality**. Many teams create waste by over-testing code, or by logging and fixing defects late, which takes time and raises costs. Lean prevents such issues before they occur.
- **Fast delivery**. Deliver value to customers as quickly as possible. Common causes of delay are excessive planning, blockers that aren't dealt with immediately, and over-engineering.
- **Empower your team**. When things go wrong, look for gaps in the work process instead of blaming people. Lean encourages respect for people through proactive communication, healthy conflict, and solving problems as a team.
- **Delay decision making** / **Defer Commitment**. Deciding late isn't irresponsible. It keeps options open longer, so the team can gather data before making important decisions.
- **Optimize the whole**. Teams often fail by releasing sloppy code for the sake of speed, or by overloading testers. Optimizing the whole means understanding the team's capacity and the downstream effects of work. The entire sequence of activities to design, build and deliver a product must be optimized, not just individual steps.

### _Strengths_

- Reduces waste, which optimizes the development process.
- Empowering the team improves its decision-making and motivation.

### _Weaknesses_

- Success depends heavily on the team's discipline and technical skills.
- Stakeholders must know what they want and stick to their decisions, so the team can move fast and keep costs low. In practice, stakeholders often struggle to make tough decisions.

### Kanban

Kanban is a Lean method for defining, visualizing, managing and continuously improving work. Work is shown on a _kanban board_, a physical or virtual board whose columns represent the stages of completion. Each _kanban card_ represents a single work item that moves across the columns. Limiting the work in progress (WIP) in each column keeps work flowing and exposes bottlenecks.
<p align="center">
  <img alt="Kanban board" src="https://user-images.githubusercontent.com/47757441/212106433-48a2e8c7-56b8-4f38-a0a9-ae46bd9940c1.png" width="430">
</p>

#### _Strengths_

- Simple and easy to understand, so the team doesn't need formal training.
- Easier to supervise than most project management approaches, since the board and cards make progress and output easy to analyze.
- Encourages collaboration, since everyone can see when a team member falls behind and step in to help.

#### _Weaknesses_

- Since tasks move continuously across the board, it's hard to predict when they will be completed.
- Hard to apply when many tasks depend on each other.
- No explicit iterations. When a card reaches the end of the board, the task is considered done and usually forgotten. For example, nothing shows that it was a first attempt that needs refinement.

## DevOps

DevOps is more a culture and a set of practices than a strict methodology. It brings together developers (Dev), who are experts in coding, and operations engineers (Ops), who are experts in monitoring, managing and controlling the IT infrastructure. They work together to deliver services that meet the organization's policies, requirements and performance standards. Operations teams include a range of experts, such as security, systems and network engineers. DevOps aims to combine the best parts of both disciplines.

A DevOps engineer introduces processes, tools and methodologies that balance needs across the software development lifecycle, from coding and deployment to maintenance and updates. This role is different from a Site Reliability Engineer (SRE). SREs do work that operations teams have historically done, but they are software engineers who replace manual work with automation.

### Foundations

- **Continuous Integration, Delivery and Deployment (CI/CD)**: automating the build, test and release of every code change, from the developer's commit up to production. See [Continuous Integration & Deployment](../Infrastructure/Automation/Continuous%20Integration%20%26%20Deployment.md) for the differences between each stage, tools and deployment strategies.
- **DevSecOps**: builds security into the software development lifecycle (SDLC). Making security part of the team's culture, processes and tools avoids silos (parts of the system isolated from the rest) and ensures that fast delivery doesn't come at the cost of security.
<p align="center">
  <img alt="CI/CD pipeline" src="https://user-images.githubusercontent.com/47757441/212539744-e9008ff5-50b8-45d0-b3b5-23c83a8d39cc.png" width="360">
</p>

### Best practices

1. Prioritize customer satisfaction.
2. Active participation of stakeholders.
3. Make use of agile methodologies.
4. Implement CI/CD.
5. Implement test automation.
6. Monitor the right metrics.
7. Integrated change management.
8. Observability (see [Monitoring Vs Observability](../Infrastructure/Observability/Monitoring.md#monitoring-vs-observability)).
9. Use [microservices](./Architectural%20%26%20Design%20Patterns.md#system-patterns) where they fit.
10. Build a collaborative culture.

### _Strengths_

- Finds configuration errors and bugs earlier.
- Improves collaboration and efficiency.
- Faster development and delivery of software.

### _Weaknesses_

- No standard process. Organizations often need to build their own processes and toolsets, which takes time and money.
- Integrating many tools and technologies often makes the IT infrastructure more complex, and harder to manage and troubleshoot.
- Requires highly experienced professionals.

## Tools

- Jira
- Trello
