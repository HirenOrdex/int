# 🪤 100 Trap-Based JavaScript Questions
> **Areas:** Array Coding · String Coding · Hoisting Traps · Closure Traps · Output Traps

---

## 🔵 SECTION 1 — Array Coding Questions (25)

---

### Q1. Generate all permutations of a string → array
**Input:** `"abc"` → **Output:** `["abc","acb","bac","bca","cab","cba"]`

```js
function permutations(str) {
  if (str.length <= 1) return [str];
  const result = [];
  for (let i = 0; i < str.length; i++) {
    const rest = str.slice(0, i) + str.slice(i + 1);
    for (const perm of permutations(rest)) {
      result.push(str[i] + perm);
    }
  }
  return result;
}
permutations("abc");
// ["abc","acb","bac","bca","cab","cba"]
```

---

### Q2. Flatten nested array to any depth
**Input:** `[1,[2,[3,[4,[5]]]]]` → **Output:** `[1,2,3,4,5]`

```js
function flatten(arr) {
  return arr.reduce((acc, val) =>
    Array.isArray(val) ? acc.concat(flatten(val)) : [...acc, val], []);
}
// OR one-liner:
[1,[2,[3,[4,[5]]]]].flat(Infinity);
```

---

### Q3. Find all pairs that sum to target
**Input:** `arr = [1,2,3,4,5,6]`, `target = 7`  
**Output:** `[[1,6],[2,5],[3,4]]`

```js
function pairSum(arr, target) {
  const seen = new Set();
  const result = [];
  for (const n of arr) {
    const complement = target - n;
    if (seen.has(complement)) result.push([complement, n]);
    seen.add(n);
  }
  return result;
}
```

---

### Q4. Rotate array by k positions (right)
**Input:** `[1,2,3,4,5]`, `k=2` → **Output:** `[4,5,1,2,3]`

```js
function rotate(arr, k) {
  const n = arr.length;
  k = k % n;
  return [...arr.slice(n - k), ...arr.slice(0, n - k)];
}
// Trap: k can be > arr.length, always use k % n
```

---

### Q5. Find the duplicate in an array of 1–n
**Input:** `[1,3,4,2,2]` → **Output:** `2`

```js
function findDuplicate(arr) {
  const seen = new Set();
  for (const n of arr) {
    if (seen.has(n)) return n;
    seen.add(n);
  }
}
// Trap: don't sort (O(n log n)) — use Set for O(n)
```

---

### Q6. Group array of objects by key
**Input:** `[{name:'A',dept:'IT'},{name:'B',dept:'HR'},{name:'C',dept:'IT'}]`  
**Output:** `{ IT: [{...},{...}], HR: [{...}] }`

```js
function groupBy(arr, key) {
  return arr.reduce((acc, item) => {
    (acc[item[key]] = acc[item[key]] || []).push(item);
    return acc;
  }, {});
}
```

---

### Q7. Find intersection of two arrays (no duplicates)
**Input:** `[1,2,2,3,4]`, `[2,2,3,5]` → **Output:** `[2,3]`

```js
function intersection(a, b) {
  const setB = new Set(b);
  return [...new Set(a.filter(x => setB.has(x)))];
}
// Trap: use Set to remove duplicates from result
```

---

### Q8. Move all zeros to end without changing order
**Input:** `[0,1,0,3,12]` → **Output:** `[1,3,12,0,0]`

```js
function moveZeros(arr) {
  const nonZero = arr.filter(x => x !== 0);
  return [...nonZero, ...Array(arr.length - nonZero.length).fill(0)];
}
// Trap: don't forget to preserve non-zero order
```

---

### Q9. Find the maximum subarray sum (Kadane's Algorithm)
**Input:** `[-2,1,-3,4,-1,2,1,-5,4]` → **Output:** `6` (subarray: `[4,-1,2,1]`)

```js
function maxSubarray(arr) {
  let maxSum = arr[0], currentSum = arr[0];
  for (let i = 1; i < arr.length; i++) {
    currentSum = Math.max(arr[i], currentSum + arr[i]);
    maxSum = Math.max(maxSum, currentSum);
  }
  return maxSum;
}
// Trap: init with arr[0], not 0 (handles all-negative arrays)
```

---

### Q10. Remove duplicates from array (multiple ways)
```js
const arr = [1,2,2,3,3,4];

// Method 1: Set
[...new Set(arr)];

// Method 2: filter + indexOf
arr.filter((v, i) => arr.indexOf(v) === i);

// Method 3: reduce
arr.reduce((acc, v) => acc.includes(v) ? acc : [...acc, v], []);

// Trap: filter+indexOf is O(n²), Set is O(n)
```

---

### Q11. Chunk array into groups of size n
**Input:** `[1,2,3,4,5,6,7]`, `n=3` → **Output:** `[[1,2,3],[4,5,6],[7]]`

```js
function chunk(arr, size) {
  const result = [];
  for (let i = 0; i < arr.length; i += size) {
    result.push(arr.slice(i, i + size));
  }
  return result;
}
```

---

### Q12. Zip two arrays together
**Input:** `[1,2,3]`, `['a','b','c']` → **Output:** `[[1,'a'],[2,'b'],[3,'c']]`

```js
const zip = (a, b) => a.map((val, i) => [val, b[i]]);
// Trap: what if lengths differ?
const zipSafe = (a, b) => Array.from({ length: Math.min(a.length, b.length) }, (_, i) => [a[i], b[i]]);
```

---

### Q13. Find first non-repeating element in array
**Input:** `[1,2,3,2,1,4]` → **Output:** `3`

```js
function firstNonRepeating(arr) {
  const freq = {};
  for (const n of arr) freq[n] = (freq[n] || 0) + 1;
  return arr.find(n => freq[n] === 1);
  // Trap: find() returns undefined if not found, not -1
}
```

---

### Q14. Sort array of objects by multiple keys
**Input:** Sort by `dept` asc, then `salary` desc

```js
people.sort((a, b) => {
  if (a.dept !== b.dept) return a.dept.localeCompare(b.dept);
  return b.salary - a.salary;
});
// Trap: localeCompare for strings, subtraction for numbers
```

---

### Q15. Get top N elements without fully sorting
**Input:** `[3,1,4,1,5,9,2,6]`, `N=3` → **Output:** `[9,6,5]`

```js
function topN(arr, n) {
  return arr.sort((a, b) => b - a).slice(0, n);
  // Better O(n log k) with min-heap, but for interviews sort is fine
}
// Trap: sort mutates original array — use [...arr].sort() if you need to preserve
```

---

### Q16. Matrix spiral traversal
**Input:**
```
[[1,2,3],
 [4,5,6],
 [7,8,9]]
```
**Output:** `[1,2,3,6,9,8,7,4,5]`

```js
function spiralOrder(matrix) {
  const result = [];
  while (matrix.length) {
    result.push(...matrix.shift());                          // top row
    matrix.forEach(row => result.push(row.pop()));          // right col
    if (matrix.length) result.push(...matrix.pop().reverse()); // bottom row
    matrix.forEach(row => result.push(row.shift()));        // left col
  }
  return result;
}
```

---

### Q17. Sliding window — max sum of k consecutive elements
**Input:** `[2,1,5,1,3,2]`, `k=3` → **Output:** `9` (5+1+3)

```js
function maxSumSubarray(arr, k) {
  let windowSum = arr.slice(0, k).reduce((a, b) => a + b, 0);
  let maxSum = windowSum;
  for (let i = k; i < arr.length; i++) {
    windowSum += arr[i] - arr[i - k];   // slide window
    maxSum = Math.max(maxSum, windowSum);
  }
  return maxSum;
  // Trap: calculate first window outside loop, then slide
}
```

---

### Q18. Two sum — return indices
**Input:** `[2,7,11,15]`, `target=9` → **Output:** `[0,1]`

```js
function twoSum(nums, target) {
  const map = new Map(); // value → index
  for (let i = 0; i < nums.length; i++) {
    const complement = target - nums[i];
    if (map.has(complement)) return [map.get(complement), i];
    map.set(nums[i], i);
  }
  return [];
  // Trap: return indices, not values; use Map not object for index lookup
}
```

---

### Q19. Merge two sorted arrays
**Input:** `[1,3,5]`, `[2,4,6]` → **Output:** `[1,2,3,4,5,6]`

```js
function mergeSorted(a, b) {
  const result = [];
  let i = 0, j = 0;
  while (i < a.length && j < b.length) {
    result.push(a[i] <= b[j] ? a[i++] : b[j++]);
  }
  return [...result, ...a.slice(i), ...b.slice(j)];
}
```

---

### Q20. Count occurrences of each element
**Input:** `['a','b','a','c','b','a']` → **Output:** `{a:3, b:2, c:1}`

```js
const freq = arr.reduce((acc, val) => ({ ...acc, [val]: (acc[val] || 0) + 1 }), {});
// Trap: spread inside reduce is O(n²) — for large arrays use:
const freq2 = {};
for (const v of arr) freq2[v] = (freq2[v] || 0) + 1;
```

---

### Q21. Generate all subsets (power set)
**Input:** `[1,2,3]` → **Output:** `[[],[1],[2],[3],[1,2],[1,3],[2,3],[1,2,3]]`

```js
function subsets(arr) {
  return arr.reduce((subs, val) => [...subs, ...subs.map(s => [...s, val])], [[]]);
}
// Trap: start with [[]] not [], otherwise first element never gets added
```

---

### Q22. Longest consecutive sequence
**Input:** `[100,4,200,1,3,2]` → **Output:** `4` (1,2,3,4)

```js
function longestConsecutive(nums) {
  const set = new Set(nums);
  let max = 0;
  for (const n of set) {
    if (!set.has(n - 1)) { // start of sequence
      let len = 1;
      while (set.has(n + len)) len++;
      max = Math.max(max, len);
    }
  }
  return max;
  // Trap: only start counting from sequence start to avoid O(n²)
}
```

---

### Q23. Array difference (elements in A not in B)
**Input:** `[1,2,3,4,5]`, `[2,4]` → **Output:** `[1,3,5]`

```js
function difference(a, b) {
  const setB = new Set(b);
  return a.filter(x => !setB.has(x));
  // Trap: convert b to Set first for O(1) lookup, not O(n) includes
}
```

---

### Q24. Find missing number in array 1 to n
**Input:** `[1,2,4,5]` (n=5) → **Output:** `3`

```js
function missingNumber(arr) {
  const n = arr.length + 1;
  const expected = (n * (n + 1)) / 2;
  return expected - arr.reduce((a, b) => a + b, 0);
  // Trap: using XOR or sum formula is O(n) and O(1) space
}
```

---

### Q25. Deep flatten and return unique sorted values
**Input:** `[3,[1,[2]],3,[4,[1]]]` → **Output:** `[1,2,3,4]`

```js
const result = [...new Set([3,[1,[2]],3,[4,[1]]].flat(Infinity))].sort((a,b) => a-b);
// Trap: sort() without comparator sorts lexicographically — [1,10,2] not [1,2,10]
```

---

---

## 🟢 SECTION 2 — String Coding Questions (25)

---

### Q26. Reverse a string (multiple ways)
```js
const str = "hello";

str.split('').reverse().join('');       // classic
[...str].reverse().join('');            // handles Unicode emojis better
Array.from(str).reverse().join('');

// Trap: str.reverse() doesn't exist — strings are immutable
```

---

### Q27. Check if string is palindrome
**Input:** `"racecar"` → `true` | `"hello"` → `false`

```js
function isPalindrome(str) {
  const clean = str.toLowerCase().replace(/[^a-z0-9]/g, '');
  return clean === [...clean].reverse().join('');
}
// Trap: "A man, a plan, a canal: Panama" — remove non-alphanumeric first
```

---

### Q28. Find longest palindromic substring
**Input:** `"babad"` → `"bab"` or `"aba"`

```js
function longestPalindrome(s) {
  let result = '';
  function expand(l, r) {
    while (l >= 0 && r < s.length && s[l] === s[r]) { l--; r++; }
    return s.slice(l + 1, r);
  }
  for (let i = 0; i < s.length; i++) {
    const odd = expand(i, i);
    const even = expand(i, i + 1);
    if (odd.length > result.length) result = odd;
    if (even.length > result.length) result = even;
  }
  return result;
}
```

---

### Q29. Anagram check
**Input:** `"listen"`, `"silent"` → `true`

```js
function isAnagram(a, b) {
  if (a.length !== b.length) return false;
  const freq = {};
  for (const c of a) freq[c] = (freq[c] || 0) + 1;
  for (const c of b) {
    if (!freq[c]) return false;
    freq[c]--;
  }
  return true;
  // Trap: sorting is O(n log n) — freq map is O(n)
}
```

---

### Q30. Count vowels in a string
```js
const countVowels = str => (str.match(/[aeiou]/gi) || []).length;
// Trap: match returns null if no match — use || []
```

---

### Q31. Compress string (run-length encoding)
**Input:** `"aaabbbccddddee"` → `"a3b3c2d4e2"`

```js
function compress(str) {
  let result = '';
  let i = 0;
  while (i < str.length) {
    let j = i;
    while (j < str.length && str[j] === str[i]) j++;
    result += str[i] + (j - i > 1 ? j - i : '');
    i = j;
  }
  return result;
  // Trap: don't add count if count is 1 (depends on problem spec — clarify!)
}
```

---

### Q32. Longest substring without repeating characters
**Input:** `"abcabcbb"` → `3` ("abc")

```js
function lengthOfLongestSubstring(s) {
  const map = new Map();
  let maxLen = 0, start = 0;
  for (let i = 0; i < s.length; i++) {
    if (map.has(s[i]) && map.get(s[i]) >= start) {
      start = map.get(s[i]) + 1; // move start past duplicate
    }
    map.set(s[i], i);
    maxLen = Math.max(maxLen, i - start + 1);
  }
  return maxLen;
  // Trap: only move start forward, never backward (use >= start check)
}
```

---

### Q33. Check if two strings are rotation of each other
**Input:** `"abcde"`, `"cdeab"` → `true`

```js
function isRotation(a, b) {
  if (a.length !== b.length) return false;
  return (a + a).includes(b);
  // Trick: if b is rotation of a, b is always a substring of a+a
}
```

---

### Q34. Title Case a string
**Input:** `"the quick brown fox"` → `"The Quick Brown Fox"`

```js
const titleCase = str =>
  str.toLowerCase().replace(/\b\w/g, c => c.toUpperCase());
// Trap: don't forget toLowerCase first — "THE QUICK" should also work
```

---

### Q35. Count occurrences of a character in string
**Input:** `"hello world"`, `'l'` → `3`

```js
const count = (str, char) => [...str].filter(c => c === char).length;
// OR
const count2 = (str, char) => str.split(char).length - 1;
// Trap: split trick — "aaa".split('a').length - 1 = 3 ✓
```

---

### Q36. Reverse words in a sentence
**Input:** `"  Hello World  "` → `"World Hello"`

```js
const reverseWords = str =>
  str.trim().split(/\s+/).reverse().join(' ');
// Trap: multiple spaces between words — use \s+ not ' '
```

---

### Q37. Check balanced parentheses
**Input:** `"({[]})"` → `true` | `"({[}])"` → `false`

```js
function isBalanced(str) {
  const stack = [];
  const map = { ')': '(', '}': '{', ']': '[' };
  for (const c of str) {
    if ('({['.includes(c)) stack.push(c);
    else if (stack.pop() !== map[c]) return false;
  }
  return stack.length === 0;
  // Trap: check stack.length === 0 at end — open brackets may remain
}
```

---

### Q38. Find longest common prefix
**Input:** `["flower","flow","flight"]` → `"fl"`

```js
function longestCommonPrefix(strs) {
  if (!strs.length) return '';
  let prefix = strs[0];
  for (let i = 1; i < strs.length; i++) {
    while (!strs[i].startsWith(prefix)) prefix = prefix.slice(0, -1);
    if (!prefix) return '';
  }
  return prefix;
}
```

---

### Q39. Convert camelCase ↔ snake_case
```js
// camel → snake
const toSnake = str => str.replace(/([A-Z])/g, '_$1').toLowerCase();
// "helloWorld" → "hello_world"

// snake → camel
const toCamel = str => str.replace(/_([a-z])/g, (_, c) => c.toUpperCase());
// "hello_world" → "helloWorld"
```

---

### Q40. Generate all combinations of a phone number (T9)
**Input:** `"23"` → `["ad","ae","af","bd","be","bf","cd","ce","cf"]`

```js
function letterCombinations(digits) {
  if (!digits) return [];
  const map = { '2':'abc','3':'def','4':'ghi','5':'jkl','6':'mno','7':'pqrs','8':'tuv','9':'wxyz' };
  let result = [''];
  for (const d of digits) {
    result = result.flatMap(combo => [...map[d]].map(c => combo + c));
  }
  return result;
  // Trap: flatMap is perfect here — avoids nested loops
}
```

---

### Q41. Count words in a string
**Input:** `"  hello   world  "` → `2`

```js
const wordCount = str => str.trim().split(/\s+/).filter(Boolean).length;
// Trap: empty string edge case — "".trim().split(/\s+/) returns [""] not []
// filter(Boolean) removes empty strings
```

---

### Q42. Truncate string to n words
**Input:** `"The quick brown fox"`, `n=3` → `"The quick brown..."`

```js
function truncate(str, n) {
  const words = str.split(' ');
  return words.length <= n ? str : words.slice(0, n).join(' ') + '...';
}
```

---

### Q43. Find all occurrences of substring
**Input:** `"ababab"`, `"ab"` → `[0, 2, 4]`

```js
function findAll(str, sub) {
  const indices = [];
  let idx = str.indexOf(sub);
  while (idx !== -1) {
    indices.push(idx);
    idx = str.indexOf(sub, idx + 1);
  }
  return indices;
  // Trap: pass idx+1 not idx+sub.length (for overlapping matches)
}
```

---

### Q44. Validate if string is a valid number
**Input:** `"3.14"` → `true` | `"3.1.4"` → `false` | `"-42"` → `true`

```js
const isValidNumber = str => !isNaN(str) && str.trim() !== '';
// Trap: isNaN("") → false (empty string coerces to 0), so trim check is needed
// isNaN(" ") → false too! Always trim first
```

---

### Q45. Capitalize first letter of each word except stop words
**Input:** `"the lord of the rings"` → `"The Lord of the Rings"`

```js
function smartTitleCase(str) {
  const stopWords = new Set(['of', 'the', 'a', 'an', 'and', 'or', 'but', 'in', 'on']);
  return str.split(' ').map((word, i) =>
    i === 0 || !stopWords.has(word) ? word[0].toUpperCase() + word.slice(1) : word
  ).join(' ');
}
// Trap: first word is ALWAYS capitalized regardless of stop words
```

---

### Q46. Decode a run-length encoded string
**Input:** `"a3b2c1"` → `"aaabbc"`

```js
function decode(str) {
  return str.replace(/([a-z])(\d+)/g, (_, char, count) => char.repeat(Number(count)));
  // Trap: count can be >9 (multi-digit) — regex \d+ handles this
}
```

---

### Q47. Find the most frequent character
**Input:** `"aabbccccdd"` → `'c'`

```js
function mostFrequent(str) {
  const freq = {};
  for (const c of str) freq[c] = (freq[c] || 0) + 1;
  return Object.entries(freq).reduce((a, b) => b[1] > a[1] ? b : a)[0];
}
```

---

### Q48. Check if string has all unique characters
**Input:** `"abcdef"` → `true` | `"hello"` → `false`

```js
const allUnique = str => new Set(str).size === str.length;
// One-liner using Set — clean and O(n)
```

---

### Q49. Interleave two strings alternately
**Input:** `"abc"`, `"123"` → `"a1b2c3"`

```js
function interleave(a, b) {
  let result = '';
  const max = Math.max(a.length, b.length);
  for (let i = 0; i < max; i++) {
    if (i < a.length) result += a[i];
    if (i < b.length) result += b[i];
  }
  return result;
  // Trap: strings may have different lengths
}
```

---

### Q50. String to integer (atoi) — handle edge cases
**Input:** `"  -42abc"` → `-42`

```js
function myAtoi(str) {
  const match = str.trim().match(/^[+-]?\d+/);
  if (!match) return 0;
  const num = parseInt(match[0]);
  const MAX = 2 ** 31 - 1, MIN = -(2 ** 31);
  return Math.max(MIN, Math.min(MAX, num));
  // Traps: leading spaces, optional sign, stop at non-digit, 32-bit overflow
}
```

---

---

## 🔴 SECTION 3 — Hoisting Traps (20)

---

### Q51. What is the output?
```js
console.log(a);
var a = 5;
console.log(a);
```
**Output:** `undefined`, `5`  
**Trap:** `var` is hoisted but **not initialized** — declaration goes to top, assignment stays.

---

### Q52. What is the output?
```js
console.log(b);
let b = 10;
```
**Output:** `ReferenceError: Cannot access 'b' before initialization`  
**Trap:** `let` is hoisted but in **Temporal Dead Zone (TDZ)** — accessing before declaration throws.

---

### Q53. What is the output?
```js
foo();
function foo() { console.log("hello"); }
```
**Output:** `"hello"`  
**Trap:** Function **declarations** are fully hoisted (with body). Calling before declaration works.

---

### Q54. What is the output?
```js
bar();
var bar = function() { console.log("world"); }
```
**Output:** `TypeError: bar is not a function`  
**Trap:** `var bar` is hoisted as `undefined`. Calling `undefined()` throws TypeError, not ReferenceError.

---

### Q55. What is the output?
```js
var x = 1;
function test() {
  console.log(x);
  var x = 2;
  console.log(x);
}
test();
```
**Output:** `undefined`, `2`  
**Trap:** Inside `test()`, `var x` is hoisted to top of function scope — shadows outer `x` but is `undefined` until assigned.

---

### Q56. What is the output?
```js
let x = 'global';
function test() {
  console.log(x);
  let x = 'local';
}
test();
```
**Output:** `ReferenceError`  
**Trap:** `let x` inside function creates a TDZ from block start — blocks access to outer `x` too.

---

### Q57. What is the output?
```js
console.log(typeof foo);
var foo = 42;
```
**Output:** `"undefined"`  
**Trap:** `typeof` with hoisted `var` returns `"undefined"`, not `"number"`.

---

### Q58. What is the output?
```js
console.log(typeof baz);
```
**Output:** `"undefined"` (no error!)  
**Trap:** `typeof` on a completely undeclared variable returns `"undefined"` instead of throwing ReferenceError. **Only `typeof` has this special behavior.**

---

### Q59. What is the output?
```js
var a = 1;
var a = 2;
console.log(a);
```
**Output:** `2`  
**Trap:** `var` allows **re-declaration** in same scope. `let`/`const` would throw SyntaxError.

---

### Q60. What is the output?
```js
function test() {
  if (true) {
    var x = 10;
  }
  console.log(x);
}
test();
```
**Output:** `10`  
**Trap:** `var` is **function-scoped**, not block-scoped — `if` block doesn't create a new scope for `var`.

---

### Q61. What is the output?
```js
function test() {
  if (true) {
    let y = 20;
  }
  console.log(y);
}
test();
```
**Output:** `ReferenceError: y is not defined`  
**Trap:** `let` is **block-scoped** — dies at end of `if` block.

---

### Q62. What is the output?
```js
console.log(add(2, 3));
console.log(sub(5, 2));

function add(a, b) { return a + b; }
var sub = function(a, b) { return a - b; }
```
**Output:** `5`, then `TypeError: sub is not a function`  
**Trap:** `add` (declaration) is fully hoisted. `sub` (expression) is hoisted as `undefined`.

---

### Q63. What is the output?
```js
var x = 10;
function outer() {
  var x = 20;
  function inner() {
    console.log(x);
  }
  inner();
}
outer();
```
**Output:** `20`  
**Trap:** Scope chain — `inner` looks up and finds `x=20` in `outer` before reaching global `x=10`.

---

### Q64. What is the output?
```js
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 0);
}
```
**Output:** `3 3 3`  
**Trap:** `var i` is shared across all iterations — by the time callbacks run, `i` is already `3`. Fix: use `let i` or IIFE.

---

### Q65. What is the output?
```js
for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 0);
}
```
**Output:** `0 1 2`  
**Trap:** `let` creates a **new binding per iteration** — each closure captures its own `i`.

---

### Q66. What is the output?
```js
var greet = "hi";
function greet() { return "hello"; }
console.log(typeof greet);
```
**Output:** `"string"`  
**Trap:** Function declaration is hoisted first, then `var greet = "hi"` overwrites it. Final type is string.

---

### Q67. What is the output?
```js
{
  function foo() { return 1; }
  foo = function() { return 2; }
  console.log(foo()); // A
}
console.log(foo()); // B
```
**Output:** A = `2`, B = `1`  
**Trap:** Browsers hoist block-scoped function declarations as `var` to outer scope with initial value. Inner reassignment doesn't affect outer. (Behavior is implementation-specific — avoid block function declarations.)

---

### Q68. What is the output?
```js
console.log(x);
{
  let x = 5;
}
```
**Output:** `ReferenceError`  
**Trap:** Block `let` is scoped to block — the `console.log` is outside the block, so `x` doesn't exist there.

---

### Q69. What is the output?
```js
const obj = { a: 1 };
obj.a = 2;
console.log(obj.a);
obj = {};
```
**Output:** `2`, then `TypeError: Assignment to constant variable`  
**Trap:** `const` prevents **rebinding** (reassigning the variable), not **mutation** of the object.

---

### Q70. What is the output?
```js
function test(a = b, b = 2) { return a + b; }
test();
```
**Output:** `ReferenceError: Cannot access 'b' before initialization`  
**Trap:** Default parameters are evaluated left to right — `a = b` runs before `b = 2` is initialized (TDZ for `b`).

---

---

## 🟣 SECTION 4 — Closure Traps (20)

---

### Q71. What is the output?
```js
function makeAdder(x) {
  return function(y) { return x + y; }
}
const add5 = makeAdder(5);
const add10 = makeAdder(10);
console.log(add5(3));
console.log(add10(3));
```
**Output:** `8`, `13`  
**Trap:** Each call to `makeAdder` creates a **separate closure** with its own `x`.

---

### Q72. What is the output?
```js
function counter() {
  let count = 0;
  return {
    inc: () => ++count,
    dec: () => --count,
    get: () => count
  };
}
const c1 = counter();
const c2 = counter();
c1.inc(); c1.inc();
c2.inc();
console.log(c1.get(), c2.get());
```
**Output:** `2 1`  
**Trap:** `c1` and `c2` each have their **own `count` variable** — closures don't share state between calls.

---

### Q73. What is the output?
```js
const fns = [];
for (var i = 0; i < 3; i++) {
  fns.push(function() { return i; });
}
console.log(fns[0](), fns[1](), fns[2]());
```
**Output:** `3 3 3`  
**Trap:** All functions close over the same `var i`. By the time they're called, `i = 3`.

```js
// Fix 1: let
for (let i = 0; i < 3; i++) { fns.push(() => i); }

// Fix 2: IIFE
for (var i = 0; i < 3; i++) {
  fns.push((function(i) { return function() { return i; }; })(i));
}
```

---

### Q74. What is the output?
```js
function outer() {
  let x = 10;
  function inner() {
    x += 5;
    return x;
  }
  return inner;
}
const fn = outer();
console.log(fn()); // A
console.log(fn()); // B
console.log(fn()); // C
```
**Output:** `15`, `20`, `25`  
**Trap:** Closure captures variable **by reference**, not by value. Each call mutates the same `x`.

---

### Q75. What is the output?
```js
let obj = { name: 'Hiren' };
function greet() { return `Hello ${obj.name}`; }
obj.name = 'Updated';
console.log(greet());
```
**Output:** `"Hello Updated"`  
**Trap:** Closure over an object holds a **reference** to the object — if the object's property changes, closure sees the change.

---

### Q76. What is the output?
```js
function createFunctions() {
  const funcs = [];
  for (let i = 0; i < 5; i++) {
    funcs.push({ index: i, fn: () => i });
  }
  return funcs;
}
const funcs = createFunctions();
console.log(funcs[2].index, funcs[2].fn());
```
**Output:** `2 2`  
**Trap:** `let` creates per-iteration binding, so `fn()` returns correct `i`. `index` is also `2` (eagerly captured at assignment time as a value — object property, not closure).

---

### Q77. What is the output?
```js
function secret() {
  let _pw = 'abc123';
  return {
    check: (pw) => pw === _pw,
    change: (newPw) => { _pw = newPw; }
  };
}
const vault = secret();
console.log(vault.check('abc123'));  // A
vault.change('xyz');
console.log(vault.check('abc123')); // B
console.log(vault.check('xyz'));    // C
```
**Output:** `true`, `false`, `true`  
**Trap:** Closure allows shared mutable state across multiple returned methods — both `check` and `change` close over the same `_pw`.

---

### Q78. What is the output?
```js
function memoize(fn) {
  const cache = {};
  return function(...args) {
    const key = JSON.stringify(args);
    if (key in cache) { console.log('cached'); return cache[key]; }
    return (cache[key] = fn(...args));
  };
}
const double = memoize(n => n * 2);
double(5);
double(5);
double(6);
```
**Output:** (nothing), `"cached"`, (nothing)  
**Trap:** Second call with same args hits cache. `key in cache` is used, not `cache[key]` truthy check — because `cache[key]` could be `0` or `false` which is falsy.

---

### Q79. What is the output?
```js
const makeMultiplier = (x) => (y) => x * y;
const double = makeMultiplier(2);
const triple = makeMultiplier(3);
console.log(double(triple(4)));
```
**Output:** `24`  
**Trap:** `triple(4)` = `12`, then `double(12)` = `24`. Closures compose cleanly.

---

### Q80. What is the output?
```js
function outer() {
  var x = 1;
  function middle() {
    var y = 2;
    function inner() { console.log(x, y); }
    inner();
  }
  middle();
}
outer();
```
**Output:** `1 2`  
**Trap:** `inner` can access both `x` (outer's scope) and `y` (middle's scope) through the **scope chain**. Three levels deep.

---

### Q81. What is the output?
```js
function once(fn) {
  let called = false, result;
  return function(...args) {
    if (!called) { called = true; result = fn(...args); }
    return result;
  };
}
const init = once(() => Math.random());
console.log(init() === init());
```
**Output:** `true`  
**Trap:** Closure caches first result — both calls return the same random value. `===` is `true` because same reference.

---

### Q82. What is the output?
```js
let x = 10;
const fn = () => x;
x = 20;
console.log(fn());
```
**Output:** `20`  
**Trap:** Arrow function closes over the **binding**, not the value at time of definition. When `fn()` is called, `x` is already `20`.

---

### Q83. What is the output?
```js
function makeTimer() {
  let seconds = 0;
  setInterval(function() { seconds++; }, 1000);
  return () => seconds;
}
const getTime = makeTimer();
// After 3 seconds...
// getTime() === ?
```
**Output:** `3` (after 3 seconds)  
**Trap:** Closure allows `setInterval` and `getTime` to share the same `seconds` variable — classic shared-state via closure pattern.

---

### Q84. What is the output?
```js
const adders = Array.from({ length: 5 }, (_, i) => () => i);
console.log(adders[3]());
```
**Output:** `3`  
**Trap:** `Array.from` with map function — `i` is the index, correctly captured per-iteration as parameter (not closure over shared variable).

---

### Q85. What is the output?
```js
function test() {
  console.log(typeof foo);
  var foo = () => "arrow";
  console.log(typeof foo);
}
test();
```
**Output:** `"undefined"`, `"function"`  
**Trap:** `var foo` is hoisted as `undefined`. After assignment, `typeof foo` is `"function"`.

---

### Q86. What is the output?
```js
function outer() {
  let count = 0;
  return {
    add: () => ++count,
    reset: () => { count = 0; }
  };
}
const a = outer(), b = outer();
a.add(); a.add(); a.add();
b.add();
a.reset();
console.log(a.add(), b.add());
```
**Output:** `1 2`  
**Trap:** `a.reset()` sets `a`'s `count` to `0`. After `a.add()`, it becomes `1`. `b`'s `count` was already `1`, becomes `2`. Independent closures.

---

### Q87. What is the output?
```js
const funcs = Array.from({ length: 3 }, function() {
  return () => this;
});
console.log(funcs[0]() === funcs[1]());
```
**Output:** `true`  
**Trap:** Arrow functions capture `this` from the outer function. All three arrow functions share the same `this` (the outer function's `this`, which is `undefined` in strict or `global` in non-strict).

---

### Q88. What is the output?
```js
function createCounter(start = 0, step = 1) {
  let count = start;
  return () => (count += step);
}
const c = createCounter(10, 2);
console.log(c(), c(), c());
```
**Output:** `12 14 16`  
**Trap:** Each call mutates `count` — starts at 10, each call adds 2.

---

### Q89. What is the output?
```js
function outer(x) {
  return function middle(y) {
    return function inner(z) {
      return x + y + z;
    };
  };
}
console.log(outer(1)(2)(3));
```
**Output:** `6`  
**Trap:** Each nested function closes over the parameter of its parent. Currying via closure.

---

### Q90. What is the output?
```js
const obj = {
  value: 42,
  getValue: function() {
    const helper = () => this.value;
    return helper();
  }
};
console.log(obj.getValue());
```
**Output:** `42`  
**Trap:** Arrow function `helper` inherits `this` from `getValue`'s context. Since `getValue` is called as method of `obj`, `this` is `obj`.

---

---

## 🟠 SECTION 5 — Output/Tricky JS Traps (10)

---

### Q91. What is the output?
```js
console.log(0.1 + 0.2 === 0.3);
console.log(Math.abs(0.1 + 0.2 - 0.3) < Number.EPSILON);
```
**Output:** `false`, `true`  
**Trap:** Floating point precision. `0.1 + 0.2 = 0.30000000000000004`. Always use `Number.EPSILON` for float comparison.

---

### Q92. What is the output?
```js
console.log([] + []);
console.log([] + {});
console.log({} + []);
```
**Output:** `""`, `"[object Object]"`, `0` (in browser console as statement) or `"[object Object]"` (in expression context)  
**Trap:** `[]` coerces to `""`. `{}` as statement = empty block, so `{} + []` = `+[]` = `0`.

---

### Q93. What is the output?
```js
console.log(typeof null);
console.log(null instanceof Object);
console.log(null == undefined);
console.log(null === undefined);
```
**Output:** `"object"`, `false`, `true`, `false`  
**Trap:** `typeof null` is `"object"` (historical bug). But `null instanceof Object` is `false`. `null == undefined` is `true` (special rule).

---

### Q94. What is the output?
```js
const arr = [1, 2, 3];
arr[10] = 11;
console.log(arr.length);
console.log(arr[5]);
```
**Output:** `11`, `undefined`  
**Trap:** Setting index 10 on length-3 array creates a **sparse array** of length 11. Unset indices return `undefined`.

---

### Q95. What is the output?
```js
console.log(1 < 2 < 3);
console.log(3 > 2 > 1);
```
**Output:** `true`, `false`  
**Trap:**
- `1 < 2` = `true`, `true < 3` = `1 < 3` = `true`
- `3 > 2` = `true`, `true > 1` = `1 > 1` = `false`

---

### Q96. What is the output?
```js
function foo(a, b = a * 2) {
  console.log(a, b);
}
foo(3);
foo(3, 0);
```
**Output:** `3 6`, `3 0`  
**Trap:** Default is only used when arg is `undefined`. Passing `0` explicitly skips the default.

---

### Q97. What is the output?
```js
const a = [1, 2, 3];
const b = a;
b.push(4);
console.log(a.length, b.length);

const c = [...a];
c.push(5);
console.log(a.length, c.length);
```
**Output:** `4 4`, `4 5`  
**Trap:** `b = a` — both reference the same array. `[...a]` — creates a shallow copy, mutations don't affect `a`.

---

### Q98. What is the output?
```js
async function main() {
  console.log('A');
  await Promise.resolve();
  console.log('B');
}
main();
console.log('C');
```
**Output:** `A C B`  
**Trap:** `await` yields execution — `C` runs synchronously before the microtask resolves and `B` runs.

---

### Q99. What is the output?
```js
Promise.resolve(1)
  .then(x => { console.log(x); return x + 1; })
  .then(x => { throw new Error('stop'); })
  .then(x => console.log(x + 1))
  .catch(e => console.log('caught:', e.message))
  .then(() => console.log('done'));
```
**Output:** `1`, `"caught: stop"`, `"done"`  
**Trap:** Third `.then` is skipped because previous threw. `.catch` handles it, then chain continues with `.then` after catch.

---

### Q100. What is the output?
```js
const obj = { a: 1, b: { c: 2 } };
const { a, b, b: { c } } = obj;
console.log(a, b, c);
b.c = 99;
console.log(obj.b.c);
```
**Output:** `1 { c: 2 } 2`, `99`  
**Trap:** Destructuring `b` gives a **reference** to the nested object. Mutating `b.c` mutates `obj.b.c`. `c` however is a primitive — it's copied, stays `2`.

---

## 📌 Trap Cheatsheet

| Trap | Rule |
|---|---|
| `var` hoisting | Hoisted as `undefined`, not value |
| `let`/`const` TDZ | Accessing before declaration = ReferenceError |
| `var` in for loop | All closures share same variable |
| `let` in for loop | New binding per iteration |
| Float comparison | Never use `===`, use `Number.EPSILON` |
| `typeof null` | Returns `"object"` (bug) |
| `[] + {}` | Coercion chaos — know the rules |
| `const` object | Prevents rebind, not mutation |
| Arrow + `this` | Inherits from lexical scope |
| Async/await order | await yields — sync code runs first |
| Closure by reference | Captures binding, not value at creation |
| `sort()` without comparator | Sorts lexicographically, not numerically |
| `Array.find` | Returns `undefined` not `-1` if not found |

---

*100 traps down. Zero surprises in the interview. 🎯*
