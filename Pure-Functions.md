A pure function is a function that for an input returns the same output without modifying anything out of its scope. Have a look at the examples below:

### First version:
```
let age = 19

function getMyAge() {
  console.log(`I'm ${age} years old.`)
}

getMyAge(age) //Returns: I'm 19 years old.
age = 20
getMyAge(age) //Returns: I'm 20 years old.
```

### Second version:

```
function getMyAge(age) {
  return `I'm ${age} years old.`
}

getMyAge(19) //Returns: I'm 19 years old.
getMyAge(20) //Returns: I'm 20 years old.
```

In the first version, the function is looking for a variable outside of your scope, changing the world in some way. In this case, the output, the ideal is only returning the value, and if we call the function, with the same argument(even there’s no argument), we get a different value. In a pure function, this is not happening because it only depends on its inputs and arguments.