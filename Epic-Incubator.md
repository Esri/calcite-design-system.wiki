# Issue Template

Title: `Epic: <description>`

Body: 

```
### Background

<!-- details -->

### Plan of action

<!-- List of key tasks with detail (subtasks are useful too) -->

- [ ] <task breakdown>
```

# Epics

## 1.0.0 

### [Existing epic] Consistent Shadow DOM usage - https://github.com/Esri/calcite-components/issues/2570 

* Audit components not using shadow DOM ☑ 
* Define consistent calcite-label clicking approach 
* Define consistent form-submitting approach 
* Define approach for a11y between label & components 

Addressed in https://github.com/Esri/calcite-components/pull/2777

### Consistent form value access/patterns - ensure form/value components have consistent APIs for a better dev experience 

* Audit relevant components and compare APIs 
* Propose consistent pattern/approach 

Addressed in https://github.com/Esri/calcite-components/pull/2777

#### Issue draft:  

Title: `Epic: Consistent form value access/patterns` 
 
Body: 
 
``` 
### Background 
 
<!-- details --> 
 
We have a few components that provide access to their value in different ways: 
 
1. `value` property 
1. `selectedItem`/`selectedItems` property 
1. `selected` property on an a selected item 
 
For consistency, form/value components should expose their associated value following the same pattern. 
 
### Plan of action 
 
<!-- List of key tasks with detail (subtasks are useful too) --> 
 
- [ ] audit relevant components and compare APIs 
- [ ] research value-access pattern 
- [ ] document agreed-upon pattern from ☝  
- [ ] update components <list depends on audit and pattern> 
``` 

### a11y improvements 

* Review a11y report to determine tasks/priorities 
* Review existing issues on repository 

#### Issue draft: 
 
Title: `Epic: a11y improvements` 
 
Body: 
 
``` 
### Background 
 
<!-- details --> 
 
Accessibility is a key concern of this project and we have identified some key items to address before 1.0.0.  
 
We will continue to make improvements, but the following list should be tackled before releasing.   
 
### Plan of action 
 
<!-- List of key tasks with detail (subtasks are useful too) --> 
 
- [ ] <violation - should have an issue linked with more breakdown> 
``` 

### Sample apps

* 3 sample apps  
* Code and doc on CDS site 

### Documentation sites

* All components need usage samples 
* All components need a code/visual preview  
* Consistent usage samples 
* (post 1.0) Tone and voice: copy, need a technical writer

#### Issue draft

``` 
Title: `Epic: Consistent usage, slot, and property documentation` 

Body: 

### Background 

Currently a lot of components do not have usage examples, are missing default slots, and have wording and syntax inconsistencies. 

### Plan of action 

Missing examples, slots, and (maybe) properties need to be added. The existing documentation needs to be consistent. 
 
- [ ] Add missing default slots - #2974 
- [ ] Make sure the wording and syntax is consistent (sentence case, verb tense, default slots have a dash e.g. `@slot - xyz`, etc) 
- [ ] Add usage examples for all components - #2860 
- [ ] Make sure the existing usage examples are up to date 
- [ ] Make sure the properties are up to date and consistent 
``` 

### Full testing for components [ongoing] 

* Automated testing on all components and variations (Screener) 

### intl/i18n support – improve usage by not requiring translation strings from end-users 

* Find stable, lightweight library to handle translation 
* Define pattern on how to set up bundles per component (follow date-picker approach?) 
* Need automated process to update translation files

### Framework integration 

* Provide doc 
* Set up as monorepo 
* Make repo public
* Patch React output-target to fix Boolean bug? 
* (post 1.0) enable all output targets from `stencil-ds-output-targets` for seamless integration story 

### Update list-item-like (need a better term) components to use action, content and default slot patterns - https://github.com/Esri/calcite-components/issues/2884 

* https://github.com/Esri/calcite-components/wiki/Property-vs-Slot 
 
### event payload typing 

* Audit custom event payload (could happen before 1.0.0) 
* Determine which ones are not needed (i.e., already have a prop on the component or should have a prop for it) and make internal (could happen before 1.0.0) 
* Only doc and type the ones that don’t have and won’t get a custom prop 

## Post 1.0.0+

### Deprecate Sass in favor of PostCSS + Tailwind CSS

* List pros/cons
* List steps to get started on the work/migration
* Ensure we don't lose any leveraged feature in the process
* Ensure dependencies are updated first

### Consistent boolean naming - https://github.com/Esri/calcite-components/issues/2115 

* Define rule on how to name booleans (could extend to methods, others?) 
* Update components to comply with rule 
* If we do this after 1.0.0, we would need to deprecate and keeping extra props along for a few releases. 

### splitting input to type-specific components 

* Deprecate calcite-input 
* List which type-specific components we need 
* Keep calcite-input deprecated until we tackle all type-specific ones 

### validation 

* Consistent UI/UX for components that support validation 
* Provide similar APIs to HTMLInputElement (e.g., validity, validationMessage, etc...) 

### layout components 

TBD (this may no longer be needed if we provide tailwind util classes)

### responsive/mobile support 

* Audit components to identify changes needed based on different viewport sizes 
* Identify best approach for adjusting components styles based on viewport (I.e., media queries) 
 
### simplify project structure 

* Drop calcite- prefix as it won't affect build output 
* Nest supporting components? 

### test speeding up - https://github.com/Esri/calcite-components/issues/2877 