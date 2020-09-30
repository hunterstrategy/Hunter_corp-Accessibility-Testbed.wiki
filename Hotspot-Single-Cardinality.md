Analysis of Solution and Identified deficiencies to address
Initial implementation and Assumptions
Solution Attempts 3.1 Attempt #1 and its outcomes 3.2 Attempt #2 and its outcome 3.3 Working Solution
Working Solution Breakdown.
Implementation Recommendations

5. Known Deficiencies and Potential Improvements

   * Single Cardinality with Checkbox: No alert is provided when Enter/Space is pressed over an unavailable item (one choice has already been selected.)  It would be helpful if an alert could be generated to remind the user that they have already selected the maximum number of choices permitted.

   * Single Cardinality with Checkbox: When user selects the initial checkbox, the screen reader output states "One selection of a maximum of one have been made; the maximum number of selections have been made; checked". If unselecting, output states: "all options have been deselected; not checked". It would be helpful to the user to hear the selection status first. If selecting the option, screen reader output would state: "Checked; One choice of a maximum of one have been made". If unselecting the option, screen reader output would state: "Not checked; zero choices of a maximum of one have been made".