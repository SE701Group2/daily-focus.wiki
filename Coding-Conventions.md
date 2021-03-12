# Frontend Coding Conventions

## Commenting
- Comments are only written when necessary. Please ensure that your comment is meaningful and helping others understand the code/logic that you have written
- Your comments should be on their own line, i.e. do not put a comment right after code
- Always put a space after the comment delimiter (//)

## File Structure
Please ensure that your components follow the below file structure:
```
MyComponent/
--- SubComponent/
--- --- index.js
--- --- style.css
--- --- test.js
--- ...
--- index.js
--- style.css
--- test.js
```

## React/JSX Style Convention
The following convention is partially adopted from the [Airbnb React/JSX Style Guide](https://airbnb.io/javascript/react/)

### Basic File Rules
- Please only include one component per file
- Always use JSX syntax

### Components
- Only use functional component with normal function declaration
```
// No
Class MyComponent extends React.Component {
    ......
}

// No
const MyComponent = () => {
    ......
}

// Yes
function MyComponent() {
    ......
}
```
- Explicitly declare all props in the component definition, with props types property defined. If the prop is not required, also specify the default prop value
```
// No
function MyComponent(props) {
    ......
}

// Yes
function MyComponent({ prop1, prop2, prop3 }) {
   ......
}
MyComponent.propTypes = {
    prop1: PropTypes.string.isRequired,
    prop2: PropTypes.bool,
    prop3: PropTypes.number
};
MyComponent.defaultProps = {
    prop2: false,
    prop3: 0
}
```

### Naming
- Use `.js` extension for all React Components
- Use PascalCase for file name, e.g. `MyComponent.js`
- Use camalCase for their instance, e.g. `const myComponent = <MyComponent />`
- Always use the component folder name as the component name. Do not directly reference the index file of the component when importing

`import MyComponent from "./MyComponent"`
- All prop names should also use camalCase, avoid using a prop name that is the same as one of the DOM attributes.

### Parentheses
- Wrap JSX tags in parentheses when they span more than one line
```
return (
    <div>
        <h1>Hello World</h1>
    </div>
);
```

### Tags
- When the tag has no children, always use a self-close tag
- When using a self-close tag, always include a single whitespace
```
// No
<MyComponent key="foo"></MyComponent>

// No
<MyComponent key="foo"/>

// Yes
<MyComponent key="foo" />
```

### String
- All String should be enclosed by double quotes `""`, not single quote