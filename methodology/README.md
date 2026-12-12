# Methodology

## Research objective

Organize public developer feedback on AI agent frameworks to identify recurring reported problems and areas for further investigation.

## Data collection

Python scripts collect GitHub issue records and, when included in the collection run, their comments.

Open and closed issues provide different kinds of information. Open issues describe unresolved or ongoing reports. Closed issues may contain explanations, fixes, or other outcomes.

A closed issue is not automatically treated as a confirmed fix.

## Classification framework

Each issue receives one overall category.

| Category | Definition |
| --- | --- |
| Product defect | Evidence suggests a problem in the software's behavior. |
| Setup / configuration | Evidence suggests a problem with installation, settings, or how the software is used. |
| Dependency / platform | Evidence suggests a compatibility problem involving another package, service, operating system, or environment. |
| Documentation gap | Necessary guidance is missing, unclear, or incorrect. |
| Feature request | The report requests a new capability or an extension to existing behavior. |
| Unclear | Available evidence does not support a confident classification. |

The overall category describes the type of problem. A separate problem area describes where it occurs, such as caching, streaming, or persistence.

## Unit of analysis

Each GitHub issue counts as one record.

When one record describes multiple distinct problems, that should be recorded separately so the additional problems remain visible without inflating the GitHub issue count.

## Evidence and review

Issue descriptions and relevant comments can provide classification evidence.

Automated classifications are preliminary. Uncertain or conflicting evidence should be flagged for human review.

## Evaluation approach

Compare automated classifications against a manually reviewed reference set.

Document disagreements and revise the classification rules when the evidence supports a change.

## Limitations

Public GitHub issues reflect reported experiences and may omit important context.

Issue counts are not a direct measure of failure rates, product quality, or the experience of all users.

Classification rules may miss unfamiliar wording or misunderstand questions, quoted text, and proposed explanations.
