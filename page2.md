link rel="stylesheet" type="text/css" href="~/Content/Site.css"  should come in the head of the page

you can use the system.web.helper webmail class to send emails

  WebMail.SmtpServer = "smtp.example.com";

                WebMail.SmtpPort = 587;

                WebMail.EnableSsl = true;

                WebMail.UserName = "mySmtpUsername";

                WebMail.Password = "mySmtpPassword";

                WebMail.From = "rsvps@example.com";

                WebMail.Send("party-host@example.com", "RSVP Notification",

((Model.WillAttend ?? false) ? "" : "not") the ?? will check whether the value is not null