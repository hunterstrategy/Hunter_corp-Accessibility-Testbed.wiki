[Hotspot Max Choice](https://hunterstrategy.github.io/Hunter_corp-Accessibility-Testbed/#/hotspot-max) was implemented to add Screen Reader enhancements to the [TestNav Max Choice Hotspot](https://tn8styleguide.testnav.com/hotspot-max-choices.php) and as an alternative to the HART multiple cardinality providing a component that implements a more robust reactive form and with max option implementations.

1. Analysis of Solution and Identified deficiencies to address:

   Primary deficiency was that a user was not given meaningful screen reader context for options in the hotspot. This would be remedied with aria-labels and aria live regions.
   
2. Initial implementation and Assumptions:

   The solution cloned the initial HART Hotspot component and then implemented a reactive form. Several attributes are used to set and track the max limit of selections and the current amount of selections. An OptionData object is used to allow for more configurable questions. custom click and submit functions are called to handle the accessibility notifications to broadcast to an aria live region. 

3. Solution Attempts:

* 3.1 Implement Hotspot with Reactive Form

* 3.2 Disabled vs Do Nothing on max count

   A major distinction is that disabled options are removed from the screen reader's scope and wont be read to a user after the max selection is made. This prevents users from gaining the full context of the question and can lead to them inadvertently providing incorrect answers, to remedy this, there is no conditional disabling of fields instead the max limit prevents additional entries from being added to the list and notifying users through the aria live region that the max limit was already reached

4. Implementation Recommendations:

   For overlaid images using checkboxes with appropriate aria labels are the main considerations. They should be part of the test question itself as the overlaid image is key to understanding how to answer the question and so the aria labels must enable the user to successfully answer the question. Reactive Forms provide significant boilerplate and pair will with Material implementations. Making the decision on how max choice is handled is important but no definitive answer is made, however going forward it is suggested to prevent values from being added instead of blanket disabling of fields.

5. Known Deficiencies and Potential Improvements:

   * No alert is provided when Enter/Space is pressed over an unavailable item (one choice has already been selected). It would be helpful if an alert could be generated to remind the user that they have already selected the maximum number of choices permitted.

   * It would be helpful for the user to hear the selection status first (reverse screen reader output). If selecting the option, output would ideally state e.g. "Clickable checkbox not checked option 1 of 4 on Maine; checked/selected; one choice of a maximum of two have been made". If unselecting the option, screen reader output would state e.g. "Clickable checkbox checked option 1 of 4 on Maine; unselected; zero/one choices of a maximum of two have been made".

   * As each item is a standalone prototype, continuing to navigate the page using the down arrow key will result in a "dead end" for the user where navigation past the final interactive item will not change the item in focus and will cause a loop in the screen reader output. After reaching the end of the page, the resulting screen reader output will either voice the current number of selections OR the status of the final interactive checkbox item (Ex. "The maximum number of selections have already been made"; "all options have been deselected"; "clickable checkbox not checked option four of four on Texas") 