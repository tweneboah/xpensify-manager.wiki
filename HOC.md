## HOC EXPLAINS

```js
import React from "react";

//HOC
//A component(HOC) that renders another component
//resuable code
//manipulating props
//It's a normal function that returns a componet
//HOC component can render many components
// Resuse code
//hijacking rendering
//For example, creating a medical applications and you want to show privilages to user to show some information like

//Non HOC Component
const Info = props => {
  console.log("INFO", props);
  return (
    <div>
        {/* This condition means that if there is a prop called isAdmin== true then render the paragraph */}
     {props.isAdmin && <p>The info is : -> {props.info}</p>}
      
    </div>
  );
};

//This will render/call a component and it will inject many functions and props to the component it's rendering

//The argument passed in represent the component it's rendering

const WithAdminWarning = WrappedComponent => {
  //Returning the component. Remember return a jsx which is the component

  //Pass in props. Remember the return value is the alternative version of Inf component
  return props => (
    <div>
      {/* This is the message you want to send along 
        2. The paragraph text is the additional info added the Info component that makes is HOC
         */}
      <p>This is a private info. Please don't share</p>
      {/* Returning the component */}
      <WrappedComponent  {...props} />
    </div>
  );
};

//Rendering a componet
//The output of this results is the alternative version of component info
const AdminInfo = WithAdminWarning(Info);

const HOC = props => {
  return (
    <div>
      <AdminInfo isAdmin={true} info ='These are your details'/>
    </div>
  );
};

export default HOC;

```
