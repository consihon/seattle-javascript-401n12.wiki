# Getting Started
- redux is a predictable state container for JS apps
- use ( npm install --save redux ) for installation

## Basics
- the whole state of the app is stored in an object tree inside a single store 
- the only way to change the state tree is to emit an action, an object describing what happened
- to specify the way the actions transform the tree, we write reducers
- the standard for writing a reducer is a pure function which takes in the current state and the action that has occured and returns the new modified state

## Motivation
- to have a more easily manageable view and handling of the state of an app in a confined number of places.

## Core Concepts
- no setters in the state 
- to change something in the state you need to dispatch an action
- we write a reducer that accepts the action to change our state.

## Three Principles
### Single source of truth
- the state of the whole application is saved within a single object tree within a single store 
### State is read only 
- The only way to change the state is to emit an action, an object describing what happened.
### Changes are made with pure functions 
- To specify how the state tree is transformed by actions, you write pure reducers.


## Actions 
- Actions are payloads of information that send data from your application to your store. They are the only source of information for the store. You send them to the store using store.dispatch().
- actions must have a type property that indicates the type of action being performed, types should be defined as string constants
- types can be defined as string literals in the type declaration 

## Reducers 
- Specify how the state changes and responds to the actions sent to the store 

## Store 
import { createStore } from 'redux'
import todoApp from './reducers'
const store = createStore(todoApp)

