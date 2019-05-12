# switch
A declarative and functional replacement of JavaScript `switch` statement 

## Installation

Install using `npm` by running

```bash
npm install @ktalebian/switch
```

## Usage 

Switch creates a declarative chains of `when` to build up your case statements:

```javascript
import Switch from '@ktalebian/switch';

const response = Switch(...variables)
    .when(Predictor, Matched)
    .otherwise(Matched)
``` 

It can take a variable number of arguments. 

The `when` clause takes two arguments, `Predictor` and `Matched` response; `Predictor` is a callback method that returns boolean whether there is a match. If there is a match, the `Matched` callback is invoked. 

The `otherwise` cause takes a `Matched` clause and is invoked if none of the `Predictors` from the `when` clause are matched.

### Examples

**Example with single argument**

```javascript
import Switch from '@ktalebian/switch';

const response = Switch(variable)
    .when(x => x < 5, () => 'ok')
    .when(x => x < 10, () => 'warning')
    .when(x => x < 100, () => 'error')
    .otherwise(() => 'critical');

// For `variable = 1`, you get `ok`, matching the 1st when clause
// For `variable = 10`, you get `error`, marching the 3rd clause
// For `variable = 1000`, you get `critical`, because none of the when clauses match, so otherwise clause is used
```

**Example with multiple arguments**

```javascript
import Switch from '@ktalebian/switch';

const response = Switch(variable1, variable2)
    .when((x, y) => x > y, () => x)
    .when((x, y) => x < y, () => y)
    .otherwise(() => x);

// This is a simple comparator that effectively performs the same task as
const max = Math.max(variable1, variable2);
```