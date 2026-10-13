# Process skill form

A skill describing a life cycle process follows the requirements ISO/IEC 33004:2015, 5.4,
sets for a process description, and the guidance of ISO/IEC TR 24774 it refers to.

| Section | Holds | Source |
|---|---|---|
| Purpose | the high-level goal of performing the process, in one statement | 33004, 5.4 |
| Outcomes | the observable results that show the purpose achieved; together necessary and sufficient for it | 33004, 5.4 a-b |
| Activities and tasks | how the outcomes are reached, each task tied to the outcome it produces | 24774; 12207 clause 6 |
| Work products | the artifacts the process produces or consumes | 15504-5 / 33061 assessment indicators |
| Hand-offs | the process or practice that receives each work product | 12207 process relations |

An outcome is one of three things (33004, 5.4):

| Kind | Example |
|---|---|
| an artifact produced | a decision record, a test report, a tagged release |
| a significant change of state | the branch merged, the issue closed |
| a constraint met | every acceptance criterion satisfied, no commit unsigned |

An outcome is observable, so it can be assessed (33004, 5.4, note 3). That is what an eval
case of the skill measures: the state the agent leaves, never the commands it used.

A description states no quality characteristic of the process beyond the basic level of a
process measurement framework (33004, 5.4 c): how well the process is managed belongs to
the assessment, not to the description.

A practice skill and a language or tool skill refine a process skill: they take its
outcomes and work products as given and state only what the practice, the language or the
tool adds.
