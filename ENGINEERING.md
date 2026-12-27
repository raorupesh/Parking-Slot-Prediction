# Parking-Slot-Prediction: engineering guide

## Business requirements

Planners need a summary of written parking feedback by district. The notebook concerns sentiment rather than real-time availability.

**Required outcome**: Trace each chart to a defined subset of feedback and distinguish missing comments from neutral sentiment.

**Acceptance scenario**: Review positive, negative and blank examples. Reconcile the displayed counts with the records retained for each district.

## Architecture

```mermaid
flowchart LR
    A["Feedback records"] ==> B["Notebook preparation"] ==> C["Sentiment labels"] ==> D["District summaries and charts"]
```

**Implementation and design references**: [SocialNetwork.ipynb](SocialNetwork.ipynb)

**Design tradeoff**: Language and sampling bias limit comparisons. Do not treat a sentiment score as a vacancy forecast.

## Software development lifecycle

This is a proposed change and release process. The checks below are acceptance criteria, not a historical test report.

1. **Plan**: Record the affected user journey and a reproducible example of the current behavior. Use the acceptance scenario above as the starting point.
2. **Design**: Identify the boundary that changes in the diagram. Describe the input, expected result and failure behavior before changing the implementation.
3. **Build**: Keep the change and its fixture together. Update the linked reference if the observable behavior changes.
4. **Verify**: Restart the notebook with a documented data snapshot. Review category totals, missing rows and plot labels before publishing.
5. **Release and maintain**: Record the revision, environment and observed results. Recheck the acceptance scenario after publication. If it regresses, restore the last verified revision and attach the failing example to the follow-up issue.

## Future enhancements

These proposals are outside the current release commitment.

* **Next**: Add a table showing comment counts beside district summaries.
* **Later**: Compare automated labels with a small manually reviewed sample and report disagreement.

## Reuse

The [MIT license](LICENSE) covers original contributions by Rupeshwar Rao. Other contributors retain their rights. Third-party code, course materials, datasets, media and dependencies remain subject to their respective terms.
