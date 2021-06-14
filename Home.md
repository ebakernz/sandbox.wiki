# Enrolment Form 
The Enrolment Form is the most technically advanced part of Whitireia, and it's built using a core library that differs from most modern SilverStripe Ltd. projects: [Vue. js](https://vuejs.org), along with its state management layer [Vuex](https://vuex.vuejs.org/en/). 
This guide serves as an introduction to the structure of the application, but we recommend reviewing the [official Vue documentation](https://vuejs.org/v2/guide/) first  if you're unfamiliar with the library - those docs give a great introduction to how Vue works. 

## The EnrolmentFormController 
This SilverStripe Controller powers the back-end of the enrolment form, and lives in the `/mysite/code/controllers` directory. Key points of interest: 
- `setAppRequirements()`: This method is responsible for gathering any initial state information that needs to be passed to the Vue App on load, and creates a script  that sets that information in a global object along with including the App code itself. It calls off to `EnrolmentFormDataService` to pull key information (such as  Programmes and Offerings). 
- `handleSubmission()`: This method takes the JSON blob sent by the form and uses the `ArtenaSubmissionService` to generate and save an XML representation of  it that will be delivered to Artena. 

## The EnrolmentApp 
*NOTE:* All file paths described past this point are relative to `/themes/_shared/src/js/enrolment/`, unless stated otherwise. 
The base of the EnrolmentApp is located in `enrolment.js`. This file pulls in the Vuex store and Vue components, and creates a Vue instance, bound to the  `#enrolment-app` element. 
Also included in this Vue instance is a call on start-up to populate the initial state from the global object referenced earlier. 
### Components 
Vue components are containers consisting of a template, logic to support any state or events required for the component to function, and optionally styles that should  be applied to the component. We've opted not to utilise the in-component styling functionality in Whitireia, as most of the styles required for the enrolment form are  also used in User Defined Forms, and are therefore provided by the website's main stylesheet. 
In Whitireia, we've tried to keep the components very simple - most are passed data to render in a certain way, and do little else. Field components, however, have  some logic to validate their contents and to push state changes the user makes up to the store. Some particularly relevant components include: 
- `TextField`: The simplest of the field components, TextField has a basic set of props, a validate method and little else. 
- `StepStatus`: Takes information on a step and displays its validity. A set of these are displayed within a `StepStatusList`, which makes up the sidebar of the form. - `ProgressButton`: Enables navigation through the form (used to create Previous and Next buttons). Can be disabled when required (e.g. when the current step is  not yet complete). 

### State Management 
This is likely the most complex part of the application. If you've worked with React and Redux before, you'll notice some similarities in the techniques used. 
We recommend reading up on [Vuex](vuex.vuejs.org/en/intro.html) before interacting with this area of the application, but we'll provide an overview of the architecture  here. Vuex splits your state system into four parts: 
- *State:* This is where the actual data lives. The base state should represent a skeleton of the layout that will be filled with actual data when the application is  started. You can see the skeleton state for this project in `store/state.js`. 
- *Mutations:* These are a set of simple methods that have exclusive write access to the State, which provides a consistent interface for pushing changes. Using the  [Vue Devtools](https://chrome.google.com/webstore/detail/vuejs-devtools/nhdogjmejiglipccpnnnanhbledajbpd?hl=en) you can see a history of every mutation call and  the resulting State. Mutations live in the aptly-named file `store/mutations.js`. 
- *Actions:* These methods act as a more accessible API for updating your state, providing abstractions for situations where network activity or multiple mutation calls  are required (among others). Actions live in `store/actions.js`. Some examples of important Actions in the EnrolmentApp are:
- `setInitialState`: This action applies base state from data that is sent with the page, including the ability to pre-populate certain fields (Area of Interest and  Programme). 
- `submit`: This action handles sending a form submission to the back-end and any required steps after this completes. 
- *Getters:* Just as Actions serve as an accessible API for updating state, Getters act as an accessible API for retrieving state. They cover situations such as  accessing an item in an array based on its ID, retrieving a 'human-friendly' version of a date, etc. Normally, you'd need to write the filters or conversions for this inline  in any component that needed them, but Getters allow you to DRY up these activities. These live in `store/getters.js`. 
There are also Mutation Types - these are a set of string constants that ensure consistency when creating and calling mutations, as they are called using a string  parameter on `commit()`. Ensure you create and utilise an associated Mutation Type any time you create a Mutation. 
You can get a sense of the flow of data by looking at how the components call different parts of the store. For example, each field component is passed a `fieldName`  which maps to a key in the `fields` section of the state, and allows the component to push information about the contents and validity of the field. 
The EnrolmentApp state is separated into three distinct sets of data: 
- `global` state, which covers any initial data provided by the `EnrolmentFormController`, such as the CSRF token, a Programme ID if the user comes from a  Programme page, field descriptions and keymaps, etc. 
- `view` state, which covers anything to do with the interface, such as the `steps` the app contains, and the `currentStep` the user is viewing. - `field` state, which maintains all field information. 
Validation 
Each field component contains a `validate(v)` method, some with basic 'isRequired' tests, others with more complex checks: 
- `EmailField` checks the format of its value, and can optionally match another field 
- etc. 
The validity of each field is tracked in state, and we have getter functions to assist with determining whether each Step is valid, and therefore whether the next step  can be entered and in what colour the step should be displayed in the `FormStatus` area. 
Conditional fields are managed with a **hidden** parameter on each field in state, which if is set to `true` will exclude the field from step validation. This can be  toggled using the `hideField` and `showField` actions. 

## Submissions 
The submission is generated by iterating over each field in state, and setting to an object of `name: value`, passing this through to the controller. Included in the  request is the session token. 

# Enrolment Form - Step creation guide 
This document describes the basic process for adding a step to the Enrolment Form. There are a few key actions required: 
- Add step and fields to State 
- Add SS template for step and fields 
- Add the new fields to the Submission XML / Spec 
- Update tests 

## Add step and fields to State 
As described in [the main Enrolment Form docs](enrolment-form.md), the EnrolmentApp uses Vuex to manage its state. We need to add the step and its fields to the  base state so that when we try to render it, the application can pull relevant configuration and in the case of fields, write values and validation information. 
Opening up `themes/_shared/src/js/enrolment/store/state.js`, take note of the two areas we need to update: 
### `state.view.steps` 
This is an array of 'step' objects, which have the following structure: 
```js 
{ 
name: 'mystep', // Will be referred to in the templates by this value 
title: 'My Step', // Will be shown in the heading of the step 
fields: [ // An array of field references used to determine if the step is valid 
'myField' // An string representation of the step's key in the state 
], 
isVisited: false, // Always set to false by default for obvious reasons 
} 
``` 
Add your step to the array, _before the `result` step_. `result` is treated specially as it represents the end of the form, so it's important to keep it at the end of the array. 

### `state.fields` 
This is an object with keys for each field on the form. Each field has the following structure: 
```js 
myField: { 
value: '', // The empty state of the field. Use [] for a CheckboxListField. 
valid: false, // Self-explanatory - no field is valid until it's validated. 
edited: false, 
hidden: true, // Only add if this field is dependent on the value of another. 
} 
``` 
Ensure you run `yarn once` to bake the new version of the state into the compiled JS. Once we have the step and fields in state, we can create a template for them. 

## Add SS template for step and fields 
Steps are split into separate templates and included in `EnrolmentFormController.ss`. Bear in mind that there are three themes, and therefore sets of templates - one  for each subsite (Whitireia / Te Auaha / WelTec) - so we'll need to do this work three times. 
`themes/{teauaha/whitireia/weltec}/templates/Includes/EnrolmentFormStepX.ss`: 
```html 
<step v-if="\$store.getters.currentStep.name == 'mystep'" name="mystep"> 
<text-field 
fieldname="myField" 
title="My Field" 
:is-required="true" 
></text-field> 
</step> 
```
Take special note of the following: 
- The `step` element has two properties: 
- A `v-if` conditional that ensures it only renders if the step is active. This check is quite verbose - with the goal of limiting 'magic' in this project, we opted to leave it  this way. 
- A `name` prop, which serves as a reference to the step in state. 
- The field has three properties: 
- A `fieldname` prop, which serves as a reference to the field in state. 
- A `title` prop, which the Field component uses as the label for the field. 
- A `:is-required` prop, which declares whether the field is required. This prop is optional, and defaults to false. Notice we use the `:` signifier to have Vue evaluate the  value, which ensures `true` is sent to the component as a boolean rather than a string. 
There are other props that can be supplied to fields - for more detail, look at the base field mixin (`/themes/_shared/src/js/mixins/field.js`) and individual Field  components. 
The last action is to include your step in the EnrolmentFormController template, along with a `step-status` element: 
```html 
<step-status-list> 
... 
<step-status part="X" name="mystep"></step-status> 
... 
</step-status-list> 
... 
<% include EnrolmentFormStepX %> 
``` 
Now that we have the appropriate state and templating in place, the front-end of the form should be functional! The new field will be sent to the submission API, but it  won't yet be applied to the XML document sent to Artena. 

## Add the new fields to the Submission XML / Spec 
Before starting this section, you'll want to confirm whether your field forms part of [the Artena Submission spec](Artena Enrolment Submission Spec v2.5.pdf). If it  does, ensure you use the right name for the element. If not, this will slightly change the place in the document that your field is output (more on this below). 
The `ArtenaSubmissionService` class handles transforming the data sent from the form into a final set of values, applying these to an XML document, and validating  the document to ensure it meets the spec. To add our field to the submission, there are three tasks. 

## Add field to `ArtenaSubmissionService::processSubmissionData()` 
If our field is a standard string that doesn't need any special handling, we can simply add it to the `$processedData` array, matching the existing formatting used on  other fields (a TitleCase key, and using the `fieldValue()` method to pull the field from the raw data). This exposes the field as a variable in the XML template. 

## Add element to `ArtenaSubmission.xsd` schema 
If your field forms part of the base spec, you'll want to add it alongside the other base level elements - otherwise, it'll need to go within the AdditionalData element.  See the below examples: 
_within spec_ 
```xsd 
... 
<!-- step 10 --> 
<xs:element name="FundingSourceCode" type="xs:string"/> 
<!-- step X --> 
<xs:element name="MyField" type="xs:string"/> 
... 
``` 
_outside spec_ 
```xsd 
... 
<xs:element name="AdditionalData" minOccurs="0" maxOccurs="1"> 
<xs:complexType> 
<xs:all> 
... 
<xs:element name="MyField" type="xs:string" minOccurs="0" maxOccurs="1" /> 
... 
``` 
It may be worth contacting Whitireia / W2 to confirm how they would like the field to be sent (the element name, type, etc.). 
Add element to `ArtenaSubmissionXml.ss` 
Finally, we need to add the new field to the template that our XML submission is generated from. Again, take note of which area you add the field to, and ensure it  has the correct element name: 
```xml 
... 
<MyField>$MyField</MyField> 
... 
``` 
You'll also need to update `ArtenaSubmissionService::hasAdditionalData()` to include your field if it forms part of that section. --- 
*Note:* We've set this field up to be mandatory both in the front-end and the back-end (if it's part of the spec); If it was optional, you'd need `minOccurs="0"  maxOccurs="1"` properties on the element in the XSD, and a `<% if $MyField != '' %>` conditional around the field in the XML template. 

## Update tests 
The new field / step should now be a fully functional part of the form & submission! In order to ensure we haven't broken any tests, run `phpunit` on the CLI and check  for failures. 
For required fields, you'll likely find that some tests fail because we need to add a demo value to the `generateJsonData()` method on `ArtenaSubmissionServiceTest`  and `EnrolmentFormControllerTest`. 
If your field is a little more advanced, and you've written a `handleMyField()` method on `ArtenaSubmissionService`, ensure you write test coverage for it! 

## Troubleshooting
If XML validation is failing, PHP will throw entirely unhelpful errors, generally stating something similar to 'one of the following fields is missing: (x, x, x, x, x, x, x)'. In  some cases, this is a red herring, and the actual issue lies elsewhere. Your best bet is to run the test suite with debug output (e.g. `Debug::dump()`) in the submission  code, and figure out what data is missing / invalid from there. 
