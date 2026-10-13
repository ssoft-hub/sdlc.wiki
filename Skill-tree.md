# Skill tree

The root is the software life cycle; under it are the 30 processes of ISO/IEC/IEEE 12207:2017
(the list checked against GOST R 57193-2025); under a process are its practices, after the
standard that refines it; under a practice are its language and tool skills. Process groups
6.1-6.4 only order the reading and have no skills of their own. A name reads right to left:
`cpp-testing` refines `testing`, a practice of `verification`. [1] is stage 1, [2] stage 2;
"from" names the skill of [ssoft-hub/ai](https://github.com/ssoft-hub/ai) whose content the
new skill takes in.

```
software-life-cycle [1]                     12207 cl. 5, 24748-1; 6.2.1 (from work-sequence)
│
├─ 6.1 Agreement processes
│  ├─ acquisition [2]                       6.1.1
│  └─ supply [2]                            6.1.2
│
├─ 6.2 Organizational project-enabling processes
│  ├─ infrastructure-management [2]         6.2.2
│  │  └─ agent-hooks [1]                    the agent's hooks and tools (from hook-scripts)
│  ├─ portfolio-management [2]              6.2.3
│  ├─ human-resource-management [2]         6.2.4
│  ├─ quality-management [2]                6.2.5; ISO 9001, ISO/IEC 90003
│  └─ knowledge-management [2]              6.2.6
│     └─ skill-authoring [1]                skills as organizational knowledge (from skill-authoring)
│
├─ 6.3 Technical management processes
│  ├─ project-planning [1]                  6.3.1; ISO/IEC/IEEE 16326 (from project-planning)
│  ├─ project-assessment-and-control [1]    6.3.2
│  │  └─ issue-tracking [1]                 issues and their states (from issue-rules)
│  │     ├─ github-issue-tracking [1]
│  │     └─ gitlab-issue-tracking [1]
│  ├─ decision-management [1]               6.3.3
│  │  └─ decision-record [1]                ADR
│  ├─ risk-management [2]                   6.3.4; ISO/IEC/IEEE 16085, IEC 31010
│  ├─ configuration-management [1]          6.3.5; IEEE 828
│  │  ├─ version-control [1]                commits, branches, merges, tags (from commit-rules)
│  │  │  ├─ git-version-control [1]         (from git-workflow)
│  │  │  └─ git-submodule-version-control [1]  (from submodule-sync)
│  │  └─ change-control [1]                 the pull request, from opening to merge (from pr-rules)
│  │     ├─ github-change-control [1]       (from github-cli)
│  │     └─ gitlab-change-control [1]       (from gitlab-cli)
│  ├─ information-management [1]            6.3.6
│  │  ├─ documentation [1]                  ISO/IEC/IEEE 26514, 26515
│  │  ├─ technical-writing [1]              language and style of text (from writing-style)
│  │  └─ artifact-placement [1]             where an artifact goes (from artifact-placement, editing)
│  ├─ measurement [2]                       6.3.7; ISO/IEC/IEEE 15939
│  └─ quality-assurance [1]                 6.3.8; audit
│
└─ 6.4 Technical processes
   ├─ business-or-mission-analysis [2]      6.4.1
   ├─ stakeholder-needs-and-requirements-definition [2]   6.4.2; ISO/IEC/IEEE 29148
   ├─ requirements-definition [1]           6.4.3; 29148 (from requirements)
   ├─ architecture-definition [1]           6.4.4; 42010, 42020 (from architecture)
   │  └─ architecture-description [1]       views and viewpoints after 42010
   ├─ design-definition [1]                 6.4.5; IEEE 1016
   │  ├─ object-modelling [1]               abstraction, encapsulation, hierarchy, cohesion
   │  │  └─ cpp-object-modelling [1]        (from cpp-encapsulation)
   │  ├─ domain-modelling [1]               (from ddd)
   │  └─ api-design [1]
   │     └─ cpp-api-design [1]              (from cpp-api-design)
   ├─ system-analysis [2]                   6.4.6; ISO/IEC 25010
   │  ├─ security-analysis [1]              threats, trust boundaries (from security-and-hardening)
   │  └─ performance-analysis [2]
   ├─ implementation [1]                    6.4.7
   │  ├─ coding [1]
   │  │  └─ cpp-coding [1]                  (from cpp-coding)
   │  ├─ code-comments [1]                  (from comments)
   │  │  └─ cpp-code-comments [1]           Doxygen (from cpp-doxygen)
   │  ├─ test-driven-development [1]        (from test-driven-development)
   │  └─ code-navigation [1]                (from code-navigation)
   ├─ integration [1]                       6.4.8
   │  └─ continuous-integration [1]         build and pipeline (from ci-cd-and-automation)
   ├─ verification [1]                      6.4.9
   │  ├─ testing [1]                        ISO/IEC/IEEE 29119 (from testing)
   │  │  ├─ cpp-testing [1]                 (from cpp-testing)
   │  │  └─ node-testing [1]                (from node-testing)
   │  └─ review [1]                         ISO/IEC 20246 (from code-review-and-quality)
   ├─ transition [1]                        6.4.10
   │  ├─ release [1]                        version and release (from release)
   │  ├─ changelog [1]                      (from changelog)
   │  └─ deployment [1]                     rollout to users (from shipping-and-launch)
   ├─ validation [2]                        6.4.11
   ├─ operation [2]                         6.4.12
   │  └─ observability [2]                  (from observability-and-instrumentation)
   ├─ maintenance [1]                       6.4.13; ISO/IEC/IEEE 14764
   │  ├─ problem-resolution [1]             (from debugging)
   │  ├─ deprecation [1]                    (from deprecation-and-migration)
   │  └─ performance-optimization [2]       (from performance-optimization)
   └─ disposal [2]                          6.4.14
```

| | Stage 1 | Stage 2 | Total |
|---|---|---|---|
| root | 1 | - | 1 |
| processes | 14 | 15 | 29 |
| practices, languages, tools | 38 | 3 | 41 |
| skills | 53 | 18 | 71 |

The root and the 29 processes are the 30 processes of the standard: 6.2.1 Life cycle model
management became the root. All 37 skills of ssoft-hub/ai find a place in the tree.
`architecture` splits three ways: the structure of the system into
`architecture-definition`, the decision record into `decision-record`, the order of
qualities into `system-analysis`.
