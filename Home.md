Welcome to the proaspnet wiki!


We can return other results from action methods besides strings and ViewResult objects. For

example, if we return a **RedirectResult**, we cause the browser to be redirected to another URL. If we

return an **HttpUnauthorizedResult**, we force the user to log in. These objects are collectively known as

action results, and they are all derived from the **ActionResult **  class. The action result system lets us

encapsulate and reuse common responses in actions. 

One way to pass data from the controller to the view is by using the **ViewBag ** object, which is a

member of the Controller base class.ViewBag is a dynamic object .