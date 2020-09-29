Drag and Drop Match was implemented to add Screen Reader enhancements to the [TestNav Match](https://tn8styleguide.testnav.com/match.php)

1. Analysis of Solution and Identified deficiencies to address

   The TestNav solution was quite robust for keyboard usage but lacked desired screen reader notification to users on the available options and status changes / movement of selections. As an example, a notification that a selection was moved form options to invertebrate, or that cats was the 3rd option in a list of 4.

2. Initial implementation and Assumptions.

   To implement a keyboard accessible drag and drop on HART, a CDKDropListGroup was implemented in addition to an interface that ensured an object structure that could be easily traverse and manage the values of each drop bay. custom drop and focus functions have been written to maintain the arrays and handle the focus of the page and would instead of the default CDKDrop functionality which would be handled by changing the `(cdkDropListDropped)="dropCustom($event)"` in the cdkDropList.

3. Solution Attempts
* 3.1 Created a working CDKDroplist implementation that moves the values around.

* 3.2 Reliability of moving options around

* 3.3 Aria Live regions 

4. Implementation Recommendations

5. Known Deficiencies and Potential Improvements