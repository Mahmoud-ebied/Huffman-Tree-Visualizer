# Smart Study Planner

A beginner-friendly web project that applies the **Fractional Knapsack Greedy Algorithm** to allocate limited study hours across subjects and maximize expected marks.

## Features
- Add and remove study subjects.
- Enter required hours and expected marks for each subject.
- Set the total available study time.
- Sort subjects by `marks per hour`.
- Allocate available time greedily, including partial hours.
- Display expected total marks, used/remaining hours, and a visual allocation chart.

## How to run
1. Download or clone this repository.
2. Open `index.html` in any modern browser.
3. Edit the sample subjects or add your own.
4. Enter available hours and click **احسب أفضل توزيع**.

No installation, server, or external library is required.

## Algorithm
For each subject:

`value_per_hour = expected_marks / required_hours`

The algorithm sorts subjects in descending order of this ratio. It then allocates as many hours as possible to the highest-ratio subject before moving to the next one. Since a subject can be partially studied, this is the **Fractional Knapsack** problem.

## Complexity
- Sorting: `O(n log n)`
- Allocation: `O(n)`
- Total time: `O(n log n)`
- Extra space: `O(n)` for the sorted topic list.

## Assumptions / limitations
- Expected marks increase linearly with study time.
- Study time can be split into fractions.
- Subjects are independent; there are no prerequisites or minimum-hour requirements.
- This is a planning estimate, not a guarantee of actual exam marks.

## Example
With 10 available hours:
- Algorithms: 4 hours, 44 marks → 11 marks/hour
- Data Structures: 3 hours, 30 marks → 10 marks/hour
- Database: 5 hours, 45 marks → 9 marks/hour

The greedy strategy chooses Algorithms first, then Data Structures, then uses the remaining time on Database.
