Today's reading and video was about building forms for your app.  It went over some of the pitfalls, and best practices for designing forms to make the best user experience possible.  Coming from the world of .NET with ASP, forms were just part of the package.  

At least we're not using web-forms, amairight???

The reading went deeper into how to code forms for React.  It talked about the methods and how to handle submits. From the reading:

"The form’s structure is similar to those of the usual HTML forms. However, each input element gets a component of its own, which we call dumb components. The container component is responsible for maintaining the state. The difference is, we're using a callback function to handle form events and then using the container’s state to store the form data. This gives your component better control over the form control elements and the form data."