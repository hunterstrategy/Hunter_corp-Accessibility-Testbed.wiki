Hotspot Single Cardinality was implemented to add Screen Reader enhancements to the [TestNav Single Cardinality Hotspot](https://tn8styleguide.testnav.com/hotspot-complex-2.php) and as an alternative to the HART multiple cardinality providing a component that implements a more robust reactive form and with max option implementations.

1. Analysis of Solution and Identified deficiencies to address:

   Primary deficiency was that a user was not given meaningful screen reader context for options in the hotspot. This would be remedied with aria-labels and aria live regions.
   
2. Initial implementation and Assumptions:

   The solution cloned the initial HART Hotspot component and then implemented a reactive form. Several attributes are used to set and track the max limit of selections and the current amount of selections. An OptionData object is used to allow for more configurable questions. custom click and submit functions are called to handle the accessibility notifications to broadcast to an aria live region. 

3. Solution Attempts:

* 3.1 Implement [Single Cardinality Hotspot with Radio Buttons](https://hunterstrategy.github.io/Hunter_corp-Accessibility-Testbed/#/hotspot-single)
   
   The Initial version was cloned from the hotspot implementation and the checkboxes were replaced with radio buttons to ensure only a single selection was made. This worked as expected and provided full accessibility and context but it was not an optimal experience as the process of navigating through the options selected them.

* 3.2 Implement [Single Cardinality Hotspot using Max Choice Implementation](https://hunterstrategy.github.io/Hunter_corp-Accessibility-Testbed/#/hotspot-single-alt)
 
   This version is an alternative to the initial radio buttons and is cloned from the max choice implementation but with different configuration settings, it provides the same single cardinality functionality while also being more robust fro screen reader usage and implements a live region for messaging the user on status.

4. Implementation Recommendations:

   Avoid standard radio buttons for the purpose of answering questions, it is too easy to change the selection inadvertently. Using the max choice hotspot with a max of 1 provides the same functionality while enforcing single choice. As an added benefit it requires affirmative user choice to select an option compared to the standard radio button.  

5. Known Deficiencies and Potential Improvements:

   * [Single Cardinality with Radio Button](https://hunterstrategy.github.io/Hunter_corp-Accessibility-Testbed/#/hotspot-single): Angular's use of radio buttons treats the set of radio buttons as one single element. As a result, only one radio button is included in the tab order; cannot consistently tab between radio button elements. User may tab into the element itself, then use arrow keys to navigate between radio button selections. By default, selected option moves with the interactive element in focus; user can press "escape" key to navigate to other radio button options without changing the current selection. 

   * [Single Cardinality with Checkbox](https://hunterstrategy.github.io/Hunter_corp-Accessibility-Testbed/#/hotspot-single-alt): No alert is provided when Enter/Space is pressed over an unavailable item (one choice has already been selected.)  It would be helpful if an alert could be generated to remind the user that they have already selected the maximum number of choices permitted.

   * [Single Cardinality with Checkbox](https://hunterstrategy.github.io/Hunter_corp-Accessibility-Testbed/#/hotspot-single-alt): When user selects the initial checkbox, the screen reader output states "One selection of a maximum of one have been made; the maximum number of selections have been made; checked". If deselecting, output states: "all options have been deselected; not checked". It would be helpful to the user to hear the selection status first. If selecting the option, screen reader output would state: "Checked; One choice of a maximum of one have been made". If deselecting the option, screen reader output would state: "Not checked; zero choices of a maximum of one have been made".

   * [Single Cardinality with Checkbox](https://hunterstrategy.github.io/Hunter_corp-Accessibility-Testbed/#/hotspot-single-alt): As each item is a standalone prototype, continuing to navigate the page using the down arrow key will result in a "dead end" for the user where navigation past the final interactive item will not change the item in focus and will cause a loop in the screen reader output. After reaching the end of the page, the resulting screen reader output will either voice the current number of selections OR the status of the final interactive checkbox item (Ex. "The maximum number of selections have already been made"; "all options have been deselected"; "clickable checkbox not checked option three of three on Houston")