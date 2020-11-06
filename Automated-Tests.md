The Striven Editor utilizes [mocha](https://mochajs.org/) for testing and [chai](https://www.chaijs.com/) for TDD style of assertion. These tests can be found in the ```demo/src/test.js``` file and are broken down into three categories of automated testing:

* Internal Testing
* Unit Testing
* Quality Assurance

**Note:** When developing the editor via the demo, you can choose to only have certain categories of tests be run by appending the category to the url. For example, using ```http://localhost:8080?grep=Internal%20Tests``` will only run the internal testing which should not limit performance.

## Internal Testing

These are tests that ensure the editor loads into a working state. Some examples of this could be checking for specific elements are attached to the DOM, toolbar options are appropriately loaded, and the editable portions of the editor are active.

## Unit Testing

The striven editor has many internal functions that purely are for utility. Most of these are found in the ```src/utils.js``` file. Essentially, any function that doesn't depend on an instance of the striven editor belongs here and should have a unit test which takes in parameters and expects a clear output.

## Quality Assurance

These are automated tests that run after the instantiation of the editor being loaded into the DOM. Many of these are asynchronous and should mimic what a user would do. For example, when a user selects the bold toolbar option, the selected content of the editor should expect to have bold applied.