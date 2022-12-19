# Version 1 Issue Summary

Version 1 is riddled with bad practices and bugs, most of which stem from it being my first implementation of a project like this.
The current version doesn't make use of **_React routing_**, handles **_animations_** inconsistently, is inefficient with it's **_request usage_**, and **_manages state_** in a very poor fashion.

## React Routing
Per [reactrouter.com](https://reactrouter.com/en/main/start/overview), "React Router enables client side routing. (...) Client side routing allows your app to update the URL from a link click without making another request for another document from the server. Instead, your app can immediately render some new UI and make data requests with `fetch` to update the page with new information." This application can benefit from react routing in the way that it allows changing the URL without additional document requests from the back-end, further clarifying whose data the user is seeing on the page.