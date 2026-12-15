<h1>AI Agent Frameworks<br>Feedback Triage and Analysis</h1>


Turning public developer feedback into structured research on AI agent frameworks.

**Status:** Work in progress

[Methodology](methodology/README.md) · [Issue categories](#issue-categories) · [Evaluation](#evaluation)

## About the Project

This project collects and analyzes public GitHub issues and comments from AI agent framework repositories.

Python scripts organize reported problems into consistent categories, helping identify patterns for further review and analysis.

## Built With

<img src="assets/built-with.png.png" alt="Built with Python, GitHub REST API, and JSON" width="500">

## Methodology

1. Collect GitHub issues and comments.
2. Apply consistent category definitions.
3. Classify reports using transparent rules.
4. Flag uncertain cases for human review.
5. Compare classifications against a manual reference.

[Read the methodology](methodology/README.md).

## Issue Categories

| Category | Description |
| --- | --- |
| Product defect | Reported problems in software behavior. |
| Setup / configuration | Installation, settings, or usage problems. |
| Dependency / platform | Compatibility and environment problems. |
| Documentation gap | Missing, unclear, or incorrect guidance. |
| Feature request | Requests for new or expanded capabilities. |
| Unclear | Insufficient evidence to classify confidently. |

Each issue also has a problem area describing where the reported problem occurs.

## Evaluation

Automated classifications are preliminary and require validation against manual review.

Disagreements help identify gaps in the classification rules and guide further improvements.

## Limitations

Public issue reports may contain incomplete information. Closed issues do not always represent confirmed fixes.

The number of reported issues does not directly measure a framework's reliability or overall quality.
