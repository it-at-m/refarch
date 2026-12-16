# Goals and prioritization

This page describes the goals of the RefArch, how topics are assessed and prioritized, and how adoption and outcomes are followed up after implementation.

## Goals

The following goals describe the direction we want to pursue, not guarantees about the current state of the RefArch or commitments to a delivery date.

### Lead the way

The RefArch should be a pioneer and an enabler for application development. It should introduce new tools, techniques and ideas and make improvements available to projects through shared solutions.

### Reduce lifecycle management effort

The RefArch should reduce lifecycle management effort by handling shared concerns centrally and making updates easier for individual applications.

- Keep RefArch projects aligned with current templates and dependencies.
- Automate lifecycle management to reduce repetitive work in projects.
- Make regular updates a straightforward part of development rather than a major undertaking.

One aspiration is that a RefArch project can be updated within one day, provided it has the necessary tests. This is a goal, not a guarantee for every project or update.

### Reduce complexity and enable effective development

The RefArch should provide a strong technical starting point with little configuration effort, and help teams develop applications effectively thereafter.

- Abstract technical complexity and reduce developers' cognitive load.
- Make best practices available across applications.
- Provide reusable integration components, examples and a point of reference for common and special cases.
- Help teams benefit from knowledge and solutions developed in other applications.

### Build knowledge and involve the development community

The RefArch should build shared knowledge and take the development community along as it evolves.

- Offer workshops and training on relevant tools, techniques and changes.
- Make relevant topics and changes transparent to developers and projects.
- Actively involve projects and gather feedback, for example through regular surveys.
- Help developers find and understand the RefArch knowledge relevant to their work.

## Topic assessment and prioritization

Ideas can originate from surveys, lifecycle management, IT security or projects. We record and assess them before deciding how to proceed.

```mermaid
flowchart TD
    ideas[Ideas] --> issue[Author creates GitHub issue]
    issue --> initial[RefArch maintainer performs initial assessment]
    initial --> meeting[RefArch team discusses the topic]
    meeting --> refine[Refine assessment]
    refine --> meeting
    meeting --> closed[Close issue]
    meeting --> backlog[RefArch team prioritizes and assigns in backlog]
```

The initial assessment identifies the topic category and, for Improve topics, considers the assessment criteria below. The team can refine the assessment during discussion before closing the issue or prioritizing and assigning it in the backlog.

### Topic categories

#### Must

Must topics have to be addressed because of external constraints or requirements. The question is not whether to implement them, but when.

#### Improve

Improve topics are potential improvements. We assess them using the criteria below to decide whether to implement them and, if so, where they belong in the backlog.

#### Explore

Explore topics are new topics that first need investigation. We use fixed timeboxes to limit the effort needed to assess whether they could become an Improve topic. Based on the findings, a topic may become an Improve or be discarded.

### Improve assessment

We assess each Improve topic against four criteria:

1. **Contribution to goals:** How strongly does the topic contribute to our [goals](#goals)?
2. **Effort:** How much work is required centrally for the RefArch and decentrally for RefArch projects and services?
3. **Impact, outcome and reach:** What value does the improvement provide, and how widely is that value distributed?
4. **Breaking change:** Would the improvement introduce a breaking change?

Each assessment must include a rationale for every criterion. Together, these assessments inform the decision on implementation and the topic's position in the backlog.

## Follow-up and outcome measurement

After implementing a change, we follow up on its adoption and compare the observed outcome with the value anticipated during assessment. Adoption shows whether projects use a change; feedback helps us understand whether it delivers the expected value.

```mermaid
flowchart LR
    output[Implemented change] --> adoption[Adoption in projects]
    adoption --> outcome[Observed outcome]
    feedback[Surveys and project feedback] --> outcome
    outcome --> comparison[Compare with anticipated value]
```

To keep the effort manageable, we examine adoption for two to three features per quarter. We inspect the relevant RefArch projects, using automation where possible, and gather feedback through community surveys and direct conversations with individual projects.

We keep the set of measures small:

- The proportion of projects that have adopted the change.
- Lifecycle management (LCM) effort in person-days.
- The time until a given number of projects have adopted the change, for example three projects.

In conversations with individual projects, we ask:

- What prevents them from adopting changes quickly?
- What are their general pain points?
- How much effort do they spend on LCM?
