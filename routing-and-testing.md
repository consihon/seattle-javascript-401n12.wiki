# es6 modules
- es6 modules are inherently 'strict'
- modules can use import and export instead of require
- You can export any top-level function, class, var, let, or const.
- es6 lets you rename imports (import {flip as flipOmelet} from "eggs.js";)
- import cant be used in function scope

# react routing 
- think about components, not static routes.

# Lifting State Up
- if we want to share state between two components, we need to lift the state of the components to the closest common ancestor and then have it passed down to each as props
- we can pass state up to the common ancestor by using a setstate that is passed down from said ancestor


