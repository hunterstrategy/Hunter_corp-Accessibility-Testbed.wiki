Hotspot Max Choice was implemented to add Screen Reader enhancements to the [TestNav Hotspot](https://tn8styleguide.testnav.com/hotspot-max-choices.php)

1. Analysis of Solution and Identified deficiencies to address

   Primary deficiency was that a user was not given meaningful screen reader context for options in the hotspot. This would be remedied with aria-labels and aria live regions.
   
2. Initial implementation and Assumptions.

   The solution uses a basic html image with Material checkboxes overlaid using custom CSS class for each option. This option may not be as robust as the TestNav implementation but is the best that could be written given an outside understanding of the TestNav Hotspot.

3. Solution Attempts
* 3.1 Add Aria Labels and Material buttons for overlaid inputs

   Simple addition of aria labels in the overlaid inputs provided necessary screen reader context. However no notification was provided to a user on a selection meaning a user might not know if the selection was successful a minor update was needed.

* 3.2 Replace Material buttons with Material Checkboxes
   
   Swapping buttons for checkboxes allowed for responsive feedback on user selections of overlaid options.

4. Implementation Recommendations

   For overlaid images using checkboxes with appropriate aria labels are the main considerations. They should be part of the test question itself as the overlaid image is key to understanding how to answer the question and so the aria labels must enable the user to successfully answer the question.


5. Known Deficiencies and Potential Improvements

   No alert is provided when Enter/Space is pressed over an unavailable item (one choice has already been selected). It would be helpful if an alert could be generated to remind the user that they have already selected the maximum number of choices permitted.