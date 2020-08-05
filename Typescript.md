# TSLint

## ERROR: `forin`
`forin  for (... in ...) statements must be filtered with an if statement`

This is to prevent you from unknowingly iterating over the unknown keys in the object. To iterator over a list of values, just change the for loop to :
```javascript
let values: string[];
for(const x of values) { .. }
```