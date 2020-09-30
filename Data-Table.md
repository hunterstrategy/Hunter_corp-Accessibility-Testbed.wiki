[Data Table](https://hunterstrategy.github.io/Hunter_corp-Accessibility-Testbed/#/example) was implemented to add Screen Reader enhancements to the [TestNav Match Table Grid](https://tn8styleguide.testnav.com/match-table-grid.php)

1. Analysis of Solution and Identified Deficiencies to Address:

   The main deficiency came from the concurrent usage of data table and child input components in the table cells. This causes screen readers to provide unhelpful information by reading table cell information instead of relevant data of the child inputs for a user to effectively answer.
   
2. Initial Implementation and Assumptions:

   The solution uses a Material Table provided with a generic DataSource object to give relevant question information. As part of the demo Material checkboxes and Material radio buttons were used to demonstrate accessibility of different input options.

3. Solution Attempts:
* 3.1 Create aria labels by tracking row and column in the data table

   The first solution sought to programatically generate relevant "Question" labels for each cell based on the column and row headers, however this structure quickly became unwieldy and unreliable as the looping and index tracking added significant complexity in non-trivial applications of Material tables so the implementation was shelved.

* 3.2 Create aria labels in the input components
 
   The second solution used an observation that the visual presentation and structure was generally not relevant to the question being asked but was a convenient means of asking multiple questions at once. Using this understanding, each input instead of needing to know relevant table information needed to ask the question of the specific cell/input. Then by removing the individual cells form the table screen reader roles it allowed focus to shift from the cell to the input while still maintaining the table structure.

4. Implementation Recommendations:

   Understanding that individual cells of a table grid question represent unique individual questions was a significant conclusion. Removing the question cells from the screen reader order by defining their elements with `attr.role=null` in the markup simplifies the table without removing context. For the input of the cell use bindings to provide a robust aria-label derived from the loop of the data source for that column and row. This was easier in a Material table as it enables referring to the data, row, and column information all at once or alternatively it can provide the desired label directly as an attribute.

5. Known Deficiencies and Potential Improvements:

   *   Using tab navigation into the radio button element (column 2) causes a block of NVDA table cell navigation shortcuts (ctrl+alt+arrow key). The user is required to hit ‘escape’ key OR to navigate past radio button element to checkbox elements (column 3) then execute table cell navigation.

   *   Angular's use of radio buttons treats the set of radio buttons as a single element. As a result, only one radio button is included in the tab order; cannot consistently tab between radio button elements. User may tab into the element itself, then use arrow keys to navigate between radio button selections. By default, selected option moves with the interactive element in focus; user can press "escape" key to navigate to other radio button options without changing the current selection. 