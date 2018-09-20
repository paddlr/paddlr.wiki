To test with Enzyme in React 16 and up, we need to install an adapter via the terminal as such:  
```npm i --save-dev enzyme enzyme-adapter-react-16```

Then we need to create a test setup file (I made it in the src folder) and populate it with this:  
*in app/src/SetupTests.js:*  
```import { configure } from "enzyme";```  
```import Adapter from "enzyme-adapter-react-16";```  

```configure({ adapter: new Adapter(), disableLifecycleMethods: true });```
