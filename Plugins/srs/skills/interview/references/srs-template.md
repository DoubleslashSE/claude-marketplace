# How the specification is laid out

Leave out sections that the system does not need. A small tool may be one page.

```markdown
# <Name>: software requirements specification

What it is, for whom, and what gets better. Two or three sentences.

## 1. Scope
In the first version / Not in the first version. Who pays whom, if money is involved.

## 2. People
| Role | What they do | What they must not see or do |

## 3. Words
Terms used in one fixed sense: "active", "working day", "late".

## 4. How it works
The main cases as short stories, then a table: what goes wrong | what happens.

## 5. Requirements
Grouped by what people do, with IDs such as BOOK-01. One rule each.

## 6. States
For each thing that lives over time: from | to | what causes it. Nothing else is allowed.

## 7. Who may do what
Roles against actions. Leave no cell open.

## 8. Messages
What is sent | to whom | when.

## 9. Quality
Size and peak, speed, languages, where and on what it is used, security, personal data: what is kept, for how long, and who sees it.

## 10. Scenarios
Given | when | then, with names, dates and amounts. The ordinary day first, then the costly mistakes. At least one for each main function and for each rule about money or access.

## 11. Trying it out
How somebody starts it, what example data it has, a login for each role, how to see messages that would have been sent, and how to move the clock.

## 12. Settings
Value | default | who may change it.

## 13. Assumptions
Everything decided without the owner, with the ID of the rule, most doubtful first.

## 14. Open questions
Question | what the text assumes meanwhile. Nothing here may stop the building.
```

If rules conflict: states first, then numbered requirements, then stories. Say so in the document.
