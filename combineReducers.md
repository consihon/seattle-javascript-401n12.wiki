# High Level:
#### as an app grows bigger, to ensure we maintain the single purpose property of our reducers and ensure our code is as dry as possible, we will want to split our reducing function into seperate functions, each managing independent parts of the state. 

### The combineReducers() function takes in an object whos values are seperate reducer functions and returns a single reducer function that can be passed into the store.


## Any reducer passed to combineReducers must satisfy these rules:

- For any action that is not recognized, it must return the state given to it as the first argument.

- It must never return undefined. It is too easy to do this by mistake via an early return statement, so combineReducers throws if you do that instead of letting the error manifest itself somewhere else.

- If the state given to it is undefined, it must return the initial state for this specific reducer. According to the previous rule, the initial state must not be undefined either. It is handy to specify it with ES6 optional arguments syntax, but you can also explicitly check the first argument for being undefined.




