[Drag and Drop Match](https://hunterstrategy.github.io/Hunter_corp-Accessibility-Testbed/#/match) and [Drag and Drop Match-Alternate Focus](https://hunterstrategy.github.io/Hunter_corp-Accessibility-Testbed/#/match-alt) were implemented to add Screen Reader enhancements to the [TestNav Match](https://tn8styleguide.testnav.com/match.php). The original [Drag and Drop Match](https://hunterstrategy.github.io/Hunter_corp-Accessibility-Testbed/#/match) moves focus to the top item in the top menu (first remaining item in "Options" menu). [Drag and Drop Match-Alternate Focus](https://hunterstrategy.github.io/Hunter_corp-Accessibility-Testbed/#/match-alt) leaves the current item selected following placement into another bay.

1. Analysis of Solution and Identified deficiencies to address:

   The TestNav solution was quite robust for keyboard usage but lacked desired screen reader notification to users on the available options and status changes / movement of selections. As an example, a notification that a selection was moved from options to invertebrate, or that cats was the 3rd option in a list of 4.

2. Initial implementation and Assumptions:

   To implement a keyboard accessible drag and drop on HART, a CDKDropListGroup was used in addition to a basic interface object that ensured easily traversed and managed the values of each drop bay. A Mat Menu was implemented that looped through the object to create the menu list of other bays to move to. Custom drop and focus functions have been written to maintain the arrays and handle the focus of the page and would instead of the default CDKDrop functionality which would be handled by changing the `(cdkDropListDropped)="dropCustom($event)"` in the cdkDropList.

3. Solution Attempts:
* 3.1 Created a working CDKDroplist implementation that moves the values around.

   Using the CDKdroplist with a child Mat-Menu component it was possible to make a successful analog to the TestNav version. This treated the buttons containing the menu as the "draggable" items that could be placed in any option. There were some issues with reliably moving with only keyboard navigation elements due to the nested complexity of the DOM which required further refinement. However all elements could be successfully read by screen readers as well as providing data on the number of options in each bay.

* 3.2 Reliability of moving options around

   This cleanup implementation focused on making robust html markup, this was done by simplifying the html structure and ensuring objects were not making recursive calls unintentionally. The custom drop functionality was refined to handle where focus would pass on a drop event. While the functionality was successful there was still a lack of context being given to a user to notify of selection movements so an aria live region would needed.

* 3.3 Aria Live regions 

  An aria live region used a string attribute of the component to "flash" messages into the live region to provide updates to the user. This attribute was set based on the results of drop functions in the controller so any relevant information could be broadcast to the user.

4. Implementation Recommendations:

   Use a CDKDropList with a nested Material Menu to create a loop over a defined structure that represents the question options and drop bays. The best way to handle focus is unknown, currently 2 options are implemented. [Basic match](https://hunterstrategy.github.io/Hunter_corp-Accessibility-Testbed/#/match) focus finds the next best item to pass focus onto after a selection, usually the first item in the list of the object that was moved (IE user places an item in either "vertebrate" or "invertebrate", focus reverts to first remaining item in the "Options" bay), OR the first item of the next list as long as its not the same item moved. The [Alternate Focus](https://hunterstrategy.github.io/Hunter_corp-Accessibility-Testbed/#/match-alt) option maintains focus on the currently selected (moved) element so a user must navigate back and forth for each selection. 

5. Known Deficiencies and Potential Improvements:

   * [Alternate Focus Drag and Drop](https://hunterstrategy.github.io/Hunter_corp-Accessibility-Testbed/#/match-alt) (NVDA): When an item is moved, the title of the page is read after the move notification, “Hunter Accessibility Research Test Bed”. Does not appear in the initial drag and drop prototype.

   * JAWS: Issue for voicing of item movement—notification still has lag time.  Issue appears to be resolved using NVDA.

   * Reviewing potential to add tables into this item might yield enhancement of accessibility controls (IE the ability to navigate selectable options via ctrl+alt+arrow keys in addition to navigation using the up/down arrow keys). 