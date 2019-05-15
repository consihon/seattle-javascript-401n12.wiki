# Conditional Rendering 
- Conditional rendering in React works the same way conditions work in JavaScript.
 <div>
      The user is <b>{isLoggedIn ? 'currently' : 'not'}</b> logged in.
 <div>

- to hide a component using a conditional, we can render using null as a conditional option

# Lists and Keys 
- if we make <li>s' in a map, we can put the result into a <ul>{listItems}</ul>,
- make sure to give keys to things we create that are held in an array <li key = {unique identifier}>

# thinking in react
- in react it is important to think of component in terms of heirarchys 
- essentially draw boxes around what we want sectioned, and smaller boxes around the things inside of them. 
- make the components as dry as possible 
 
# 