# swe-sr-1-3

## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```
## Question 1

Read the documentation for `findIndex` and `indexOf` on MDN:
- [findIndex](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/findIndex)
- [indexOf](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf). 

Explain the difference between the methods and explain when you would choose one over the other. Provide examples to enhance your response.

### Response

In JavaScript, both indexOf() and findIndex() are array methods used to locate elements, but they differ in their approach and capabilities. indexOf() is used to find the first occurrence of a specific value within an array. It directly compares the searchElement provided as an argument to the elements in the array using strict equality (===).

Look at this example:
```array.indexOf(searchElement, fromIndex)
```
searchElement represents the value to search for, while fromIndex is the index where the search starts. The index where searchElement first appears is returned immediately. indexOf can only search for primitive values and can't be used to find an element based on complex conditions.

findIndex() is used to find the first element in an array that satisfies a specified condition defined by a callback function. This offers much more flexibility in searching.

Look at this example:
```array.findIndex(callbackFunction(element, index, array), thisArg)
```
The callbackFunction is a function that is executed for each element in the array. It should return true if the element satisfies the condition, and false otherwise. thisArg is the value to use as "this" when executing the callbackFunction. The return value is the index of the first element for which the callbackFunction returns a truthy value, or -1 if no element satisfies the condition. findIndex allows you to define custom search logic based on an element's properties, values, or any other criteria you can express in a function.


Personally I think that findIndex is better because it allows you to search for way more than simple primitive values with whatever conditions you want to add.