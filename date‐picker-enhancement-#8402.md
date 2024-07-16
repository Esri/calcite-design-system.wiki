### Date-picker Enhancement  
* Issue: https://github.com/Esri/calcite-design-system/issues/3455 (_Though issue mentions about month-picker and year picker, PR 8402 focuses on date-picker experience only_) 
* PR https://github.com/Esri/calcite-design-system/pull/8402 
* Figma : [Spec](https://www.figma.com/design/eP9IJjZV95HVKRCbNmW6eX/Input-Date-Picker-Redesign-[3455]?node-id=898-42232&t=Mw0IfMsfO5ejjwqD-0 ) 

**I will be out on vacation starting July-05 and this notes will help navigate & contribute to the date-picker enhancement PR. **

#### Current status:  
The enhancements are completed for major part pending responsive design. 
Developers are encouraged to make any required changes to the current version and please make sure to add appropriate tests.   

Todo Tasks: 
- [ ] Responsive layout.
- [ ] Active day in non current month & year should not be similar to current day. Refer to the third point here https://github.com/Esri/calcite-design-system/pull/8402#issuecomment-2206975323 
- [ ] design feedback items https://github.com/Esri/calcite-design-system/pull/8402#issuecomment-2206975323


_Will itemize and add all the pending tasks once I receive feedback from design & Code._

----------------------------------------------------------------------------------------------------------------------------------------------

#### Contribution Guidelines:  
* For the ease of review and maintenance, please create a new branch following calcite conventions based out of `anveshmekala/3455-add-month-and-year-picker` when you start working. This helps in keeping the existing code as base line and changes will go through E2E tests and chromatic screenshots. 
* Once issues is fixed or enhancement is complete before installing the PR into `anveshmekala/3455-add-month-and-year-picker`, please follow calcite convention for code installation. 
* Once installed , E2E tests and chromatic tests on `anveshmekala/3455-add-month-and-year-picker` should be passing.  

> _Note:_ If creating multiple branches specific to each task out of anveshmekala/3455-add-month-and-year-picker to tackle individual items helps, devs are encouraged to use that approach to install one PR at a time into the base anveshmekala/3455-add-month-and-year-picker branch.   

#### Resources:  
* code, component architecture related queries please reach out to Franco.
* design and UX related questions please reach out to Skye.
* accessibility related questions please reach out to Kitty.   

----------------------------------------------------------------------------------------------------------------------------------------------

#### Installing PR 8402:  

- [ ] Once specs are complete, please make sure all active branches based out of anveshmekala/3455-add-month-and-year-picker are either installed.
- [ ] design & code review of PR 8402. 
- [ ] accessibility review of PR 8402. 
- [ ] Watch out for any test failure or UI differences in chromatic.  

#### After installation:  
* Watch out for any issues related to date-picker. 
* Drop a message in Core-Development channel which helps other developers working on items related to date-picker to resolve merge conflicts * Resolve merge conflicts on tokenization PR https://github.com/Esri/calcite-design-system/pull/8594 if open.     