# Algorithm Article Template

> This is the template that you should follow when writing new algorithm solutions or adding content, always make sure the latest version of this template is implemented on your [pull request](PULL_REQUEST_TEMPLATE)

##  

# Algorithm Find the Symmetric Difference

:triangular_flag_on_post: Remember to use [**`Read-Search-Ask`**](FreeCodeCamp-Get-Help) if you get stuck. Try to pair program :busts_in_silhouette: and write your own code :pencil:

### :checkered_flag: Problem Explanation:

Symmetric difference is the difference between two sets i.e., the collection of elements which are members of either set but not both.

In the symmetric difference algorithm, you would work through the arrays of numbers in this manner: sym(A, B, C) translates to sym(sym(A, B), C) i.e., the symmetric difference of set A and set B is found first and then, the symmetric difference of the resultant set and set C is found.

Example: sym([1, 2, 5], [2, 3, 5], [3, 4, 5]) equals [1, 4, 5].

For more explanation please view the original post at https://www.freecodecamp.org/learn/coding-interview-prep/algorithms/find-the-symmetric-difference

#### Relevant Links

- [JS Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)
- [JS Set](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)

## :speech_balloon: Hint: 1

Think of apply the function to all arguments, so you `Array.prototype.reduce` can be a great help!

> _try to solve the problem now_

## :speech_balloon: Hint: 2

Your function must not consider a number that belongs to more than more arrays. So you should think about uniqueness. You can use `Array.prototype.filter` to achieve this 

> _try to solve the problem now_

## :speech_balloon: Hint: 3

Finally, the resulting array must contain only unique values (no duplicates). So you can use `Set Data Structure` to guarantee uniqueness.

> _try to solve the problem now_

## Spoiler Alert!

![687474703a2f2f7777772e796f75726472756d2e636f6d2f796f75726472756d2f696d616765732f323030372f31302f31302f7265645f7761726e696e675f7369676e5f322e676966.gif](https://files.gitter.im/FreeCodeCamp/Wiki/nlOm/thumb/687474703a2f2f7777772e796f75726472756d2e636f6d2f796f75726472756d2f696d616765732f323030372f31302f31302f7265645f7761726e696e675f7369676e5f322e676966.gif)

**Solution ahead!**

## :advanced: Advanced Code Solution:

```javascript
const sym = (...args) => {
  // Merge all the different arrays and remove duplicate elements it means elements that are present both on two related arrays
  let tab = args.reduce((a, b) => [
    ...a.filter(i => !b.includes(i)),
    ...b.filter(j => !a.includes(j))
  ], []);
  // Then remove the rest of duplicated values and sort the obtained array
  return Array.from(new Set(tab)).sort((a, b) => a - b);
}
```

:rocket: [Run Code](https://repl.it/@PatrissolJuns/symmetricdifference)

### Code Explanation:

First, I use `reduce` to loop over all the arrays and also to end up with one value.
Then for each loop, I tried to get the difference between the previousArray and the currentArray by using `filter` which will remove all elements that belongs to both of them.

Finally, As I said on hint, I use Set to remove to duplicated values since its guarantee with Set and then I transform back to Array using `Array.form` so that I can easily sort the obtained array to finally end up with the answer

### :trophy: Credits:

If you found this page useful, you may say thanks to the contributors by copying and pasting the following line in the main chat:

## :clipboard: NOTES FOR CONTRIBUTIONS:

- :warning: **DO NOT** add solutions that are similar to any existing solutions. If you think it is **_similar but better_**, then try to merge (or replace) the existing similar solution.
- Add an explanation of your solution.
- Categorize the solution in one of the following categories &mdash; **Basic**, **Intermediate** and **Advanced**. :traffic_light:
- Please add your username only if you have added any **relevant main contents**. (:warning: **_DO NOT_** _remove any existing usernames_)

> See :point_right: [**`Wiki Challenge Solution Template`**](Wiki-Template-Challenge-Solution) for reference.
