Part 2: KPI Framework, Business Experiment Analysis & Decision Recommendation

## Business Problem

The company launched a new onboarding and activation experience for new users. An A/B experiment was conducted where users were divided into two groups:

- Control Group: Existing onboarding experience
- Treatment Group: New onboarding experience

The business must decide whether the new onboarding experience should be launched to all users.

The decision impacts new users, product managers, marketing teams, and overall business growth.

The primary objective is to improve user conversion from signup to paid customer while maintaining a positive user experience.

Before making a final recommendation, the experiment results must show a statistically meaningful improvement in the primary success metric without negatively affecting guardrail metrics such as refund rate, support tickets, engagement score, or days to convert.

## North Star Metric

### Selected North Star Metric

_Paid Conversion Rate_

### Why this is the main success metric

The purpose of the new onboarding campaign is to convert more users into paying customers. Paid Conversion Rate directly measures whether the new onboarding experience successfully increases business revenue.

### Why other metrics are supporting metrics

- Landing page visit rate measures initial interest.
- Trial start rate measures activation.
- Onboarding completion rate measures user progress.
- Revenue per user measures financial performance.
  These metrics help explain user behavior but do not directly represent the main business goal.

### How this metric supports business growth

A higher Paid Conversion Rate increases paying customers, improves revenue, and indicates a more effective onboarding experience.

### Risks of optimizing only this metric

Focusing only on Paid Conversion Rate could increase refunds, support tickets, or reduce user satisfaction. Therefore, guardrail metrics such as Refund Rate, Support Ticket Rate, Engagement Score, and Days to Convert must also be monitored.

## Experiment Analysis Approach

- Data quality checks
- KPI calculation
- Control vs Treatment comparison
- Segment analysis
- Hypothesis testing
- Guardrail metric evaluation

## Hypothesis Test Summary

The Treatment group achieved a higher Paid Conversion Rate than the Control group. Based on the experiment results, the Null Hypothesis was rejected.

## Guardrail Metrics Considered

- Refund Rate
- Support Ticket Rate
- Average Days to Convert

## Final Recommendation

Launch the new onboarding campaign while continuing to monitor guardrail metrics after deployment.

## Assumptions and Limitations

The analysis is based on the provided experiment dataset and does not include long-term customer behavior.

## Screenshots Included

- summary_metrics.png
- hypothesis_test_output.png
- kpi_tree_preview.png
