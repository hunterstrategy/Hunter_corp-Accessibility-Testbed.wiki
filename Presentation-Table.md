Presentation Table was implemented to add Screen Reader enhancements to the [TestNav Match Table Grid](https://tn8styleguide.testnav.com/match-table-grid.php) and as an alternative to the HART Data Table by making a component that is easier for less proficient screen reader users to use by not incorporating table navigation.

1. Analysis of Solution and Identified deficiencies to address

   During the Data table implementation, it was noted that some screen reader users may have a hard time understanding table navigation as a concept and would have a harder time using a data table versus a more straightforward input option. this implementation seeks to provide that by completing removing the table in the scope of the screen reader while still using the same data.
   
2. Initial implementation and Assumptions.

   The solution uses a basic html table solution looping over a generic DataSource object to provide relevant question information. Material checkboxes and Material radio buttons were used to demonstrate accessibility of different input options.

3. Solution Attempts
* 3.1 Create a Material table and remove roles

   The first solution cloned the data table implementation and then removed role attributes from almost all DOM elements and set `role="presentation"` for almost all DOM elements with the exception of the inputs which were nested in a `<div></div.` tag. while the navigation was more simple there were navigation issues that occurred from using a radio button on the y axis that caused disorienting Screen reader and tab traversal so a rework was done to improve usability.

* 3.2 Invert The X and Y axis and simplify the table
 
   The second solution noted that when presenting information to a user, having inputs that go back and forth with focus can be very confusing, especially with radio buttons. To address this, the mat table became a standard html table so that the x and y axis could be flipped, allowing for the radio button input and checkbox input to be on rows and allow from traversal of the DOM to be more intuitive where the questiong being asked were read top down left right fully before moving to the next question. This in addition to setting all roles to presentation allows the table to act as a standard series of questions while maintaining the visual presentation for users.

4. Implementation Recommendations

   Using a table to provide a different experience for users is helpful but if the table is purely a visual convenience to ask questions it is possible a table representation is not the appropriate choice for those questions. however using the aria-labels and basic looping in coordination with setting table roles to presentation makes a very easy to navigate table. setting the axis for the questions so that they are read in order by related questions is a noted consideration to make as well. radio buttons are not a good input for tables as the way they handle and maintain focus can allow inputs to be skipped unknowingly by users.




5. Known Deficiencies and Potential Improvements