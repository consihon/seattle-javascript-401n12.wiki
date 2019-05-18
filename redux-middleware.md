# High Level:
### People use Redux middleware for logging, crash reporting, talking to an asynchronous API, routing, and more.

## example:
const thunk = store => next => action =>

  typeof action === 'function'

    ? action(store.dispatch, store.getState)

    : next(action)


// You can use all of them! (It doesn't mean you should.)

const todoApp = combineReducers(reducers)

const store = createStore(

  todoApp,

  applyMiddleware(

    rafScheduler,

    timeoutScheduler,

    thunk,

    vanillaPromise,

    readyStatePromise,

    logger,

    crashReporter

  )

)