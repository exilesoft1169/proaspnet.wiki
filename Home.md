Welcome to the proaspnet wiki!


We can return other results from action methods besides strings and ViewResult objects. For

example, if we return a **RedirectResult**, we cause the browser to be redirected to another URL. If we

return an **HttpUnauthorizedResult**, we force the user to log in. These objects are collectively known as

action results, and they are all derived from the **ActionResult**  class. The action result system lets us

encapsulate and reuse common responses in actions. 

One way to pass data from the controller to the view is by using the **ViewBag** object, which is a

member of the Controller base class.ViewBag is a dynamic object .


@Html.TextBoxFor(x => x.Phone)

The HTML **TextBoxFor**helper method generates the HTML for an input element, sets the type

parameter to text, and sets the id and name attributes to Phone, the name of the selected domain class

property, like this:

<input id="Phone" name="Phone" type="text" value="" />


@using (Html.BeginForm()) {

...form contents go here...

}

Normally, when applied like this, the using statement ensures that an object is disposed of when it

goes out of scope. It is commonly used for database connections, for example, to make sure that they are

closed as soon as a query has completed. (This application of the using keyword is different from the kind

that brings classes in a namespace

make sure every method has the HttpGet and HttpPost attributes


As noted earlier, we used a nullable bool for the WillAttend property. We did this so that we could apply

the Required validation attribute. If we used a regular bool, the value we received through model binding could be

only true or false, and we wouldn’t be able to tell if the user had selected a value. A nullable bool has three

possible values: true, false, and null. The null value will be used if the user hasn’t selected a value, and this

causes the Required attribute to report a validation error.


helpful—we need to provide the user with

some indication of what the problem is and why we couldn’t accept their form submission. We do this by

using the Html.ValidationSummary helper method

return View("Thanks", guestResponse) will return a different view called thanks.

Following code is a simple explanation of yes and no selection in a dropdownbox in mvc
@Html.DropDownListFor(x => x.WillAttend, new[] {

new SelectListItem() {Text = "Yes, I'll be there",

Value = bool.TrueString},

new SelectListItem() {Text = "No, I can't come",

Value = bool.FalseString}

}, "Choose an option")


To add validations in red color you ave to add the following to Site.css in Content folder and reference it

.field-validation-error {color: #f00;}

.field-validation-valid { display: none;}

.input-validation-error { border: 1px solid #f00; background-color: #fee; }

.validation-summary-errors { font-weight: bold; color: #f00;}

.validation-summary-valid { display: none;}

**<link rel="stylesheet" type="text/css" href="~/Content/Site.css" />**





