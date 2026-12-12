<h1>AI Agent Frameworks<br>Feedback Triage and Analysis</h1>


Turning public developer feedback into structured research on AI agent frameworks.

**Status:** Work in progress

[Methodology](methodology/README.md) · [Issue categories](#issue-categories) · [Evaluation](#evaluation)

## About the Project

This project collects and analyzes public GitHub issues and comments from AI agent framework repositories.

Python scripts organize reported problems into consistent categories, helping identify patterns for further review and analysis.

## Built With

<p>
  <img src="https://img.shields.io/badge/Python-EAF2F8?style=flat-square&logo=python&logoColor=3776AB" alt="Python" height="28">
  <img src="https://img.shields.io/badge/GitHub_REST_API-333333?style=flat-square&logo=github&logoColor=white" alt="GitHub REST API" height="28">
  <img src="https://img.shields.io/badge/JSON-E5E5E5?style=flat-square&logo=json&logoColor=333333" alt="JSON" height="28">
</p>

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
