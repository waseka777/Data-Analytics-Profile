# Service-Learning Survey Analysis

Do students feel that service learning improves their education? This project analyzes 615 survey responses collected for the Chandler Center at Southern New Hampshire University, from Fall 2022 to Fall 2025, using Python, pandas and matplotlib.

## Key Findings

More than 8 in 10 students who gave a rating agreed with each statement below.

| Survey topic | Agree or strongly agree | Valid ratings |
|---|---|---|
| Increased social awareness (Q5) | **87%** | 512 |
| Enhanced learning (Q1) | **82%** | 510 |
| More likely to volunteer (Q2) | **82%** | 511 |

![Stacked bars showing how students rated social awareness, learning and volunteering, from strongly disagree to strongly agree](charts/rating_breakdown.svg)

Percentages leave out "Did not participate / N/A" responses and invalid values.

## Results by Question

These charts count every response on the 1 to 5 scale. The gray bar is "Did not participate / N/A", which is left out of the percentages above.

### Did service learning enhance learning?

![Q1 responses: N/A 99, strongly disagree 31, disagree 60, agree 199, strongly agree 220](charts/q1_learning.svg)

### Are students more likely to volunteer?

![Q2 responses: N/A 98, strongly disagree 25, disagree 67, agree 224, strongly agree 195](charts/q2_volunteer.svg)

### Did social awareness increase?

![Q5 responses: N/A 97, strongly disagree 18, disagree 49, agree 214, strongly agree 231](charts/q5_social_awareness.svg)

## Recommendations for the Chandler Center

- Use the social awareness result, the strongest of the three, when promoting service-learning courses.
- Follow up on the 18% of raters who did not agree that service learning enhanced their learning.
- Record "Did not participate / N/A" separately from the rating scale so it is not mistaken for a low score.

## Data

Responses were combined from seven semester files.

![Column chart of survey responses by semester: Fall 2022 194, Spring 2023 97, Fall 2023 90, Spring 2024 36, Fall 2024 96, Spring 2025 46, Fall 2025 56](charts/responses_by_semester.svg)

Rating scale: 1 = Did not participate / N/A, 2 = Strongly disagree, 3 = Disagree, 4 = Agree, 5 = Strongly agree.

The raw survey files are not included in this repository.

## Method

1. Combined the seven semester files with pandas.
2. Excluded 0s, which are not on the scale, and 1s, which mean "Did not participate / N/A".
3. Calculated the share of remaining ratings that were 4 or 5.

The code is in the [project notebook](CIS530_Final_Project_Service_Learning_Data_Exploration.ipynb).

## Limitations

- Results are self-reported and there is no comparison group, so they do not prove that service learning caused a change.
- Some semesters have few responses, so differences between semesters should be read with caution.
- Students who answered the survey may differ from those who did not.

## Next Steps

- Compare results across departments with enough responses.
- Compare responses with outcomes such as GPA and retention.

## Author

Waseka Islam

Completed for CIS 530: Designing Decision Support Systems, Southern New Hampshire University.
