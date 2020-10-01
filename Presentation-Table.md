[Presentation Table](https://hunterstrategy.github.io/Hunter_corp-Accessibility-Testbed/#/table) was implemented to add Screen Reader enhancements to the [TestNav Match Table Grid](https://tn8styleguide.testnav.com/match-table-grid.php) and as an alternative to the HART [Data Table](https://hunterstrategy.github.io/Hunter_corp-Accessibility-Testbed/#/example) by making a component that is easier for less proficient screen reader usage by not incorporating table navigation.

1. Analysis of Solution and Identified deficiencies to address:

   During the Data table implementation, it was noted that some screen reader users may have a hard time understanding table navigation as a concept and would have a difficulty using a data table versus a more straightforward input. This implementation seeks to provide that by completing removing the table from the scope of the screen reader while still using the same configurable data.
   
2. Initial Implementation and Assumptions:

   The solution uses a basic html table looping over a generic DataSource object to provide relevant question information. Material checkboxes and Material radio buttons were used to demonstrate accessibility of different inputs.

3. Solution Attempts:
* 3.1 Create a Material table and remove roles

   The first solution cloned the data table implementation and removed role attributes from almost all DOM elements, setting `role="presentation"`, with the exception of the inputs which were nested in a `<div></div.` tag. While the navigation was simple there were minor issues that occurred from using a radio button on the y axis that caused disorienting screen reader and tab navigation so a rework was done to improve usability.

* 3.2 Invert The X and Y axis and simplify the table
 
   The second solution noted that when presenting information to a user, having inputs that go back and forth with focus can be very confusing, especially with radio buttons. To address this, the mat table was reworked as standard html table so the x and y axis could be flipped. This allowed for the radio button input and checkbox input to be on rows and making traversal of the DOM more intuitive. The question being asked are now read top-bottom left-right before moving to the next question. This in addition to setting all roles to presentation allows the table to act as a standard series of questions while maintaining the visual presentation for users.

4. Implementation Recommendations:

   Using a table to provide a different experience for users is helpful, but if the table is purely a visual convenience to ask questions it is possible a table representation is not the appropriate choice for the question. Using the aria-labels and basic looping in coordination with setting table roles to presentation makes a easily navigable table. Setting the axis for the questions so that they are read in order by related questions is a noted consideration to make as well. Radio buttons are not a good input for tables as the way they handle and maintain focus can allow inputs to be skipped unknowingly by users.

5. Known Deficiencies and Potential Improvements:

   * Angular's use of radio buttons treats the set of radio buttons as one single element. As a result, only one radio button is included in the tab order; cannot consistently tab between radio button elements. User may tab into the element itself, then use arrow keys to navigate between radio button selections. By default, selected option moves with the interactive element in focus. 

   * Consider replacing radio buttons of the top ("is bald headed") row with "max choice of one" checkbox implementation similar to the [Single Cardinality with Checkbox](https://hunterstrategy.github.io/Hunter_corp-Accessibility-Testbed/#/hotspot-single-alt) item. 