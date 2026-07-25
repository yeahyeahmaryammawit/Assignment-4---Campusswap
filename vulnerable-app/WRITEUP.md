# Maryammawit Yohannes
# Assignment 4 - CYSE 411


V1 - SQL Injection

The login and search features were building SQL queries by pasting user input directly into the string, which meant an attacker could type SQL instead of a real username or search term and the 
database would just run it.

For the login bypass I used `quartermaster' --` as the username. The single quote ended the string early and the -- commented out the rest of the query including the password check, so it logged me 
in as quartermaster without needing the real password. For the data dump I used a UNION SELECT payload in the search bar that pulled every username and 
password out of the users table and displayed them in the results page.

I fixed both by switching to parameterized queries with ? placeholders. Now the database always treats input as data and never as part of the query, so the injection doesn't work anymore. Normal 
login and search still works fine.

The limit is that parameterized queries only protect against SQL injection. They don't catch other logic problems like someone accessing data they shouldn't be able to see even with a valid login.


V2 - Stored XSS + Content Security Policy

The comment section  was taking whatever users typed and putting it straight into the HTML without encoding it first. So if you posted a script tag as a comment, the browser would actually run it 
for every person who loaded the page.

I posted `<script>alert(document.cookie)</script>` as a comment on item 1 and it fired an alert showing the session cookie whenever anyone visited that listing. This is worse than reflected XSS 
because the victim just has to open the page, they don't need to click anything.

I fixed it by wrapping the comment body in the existing esc() helper in views.js, which converts characters like < and > into their HTML entities so they show as text instead of being parsed as 
markup. I also added a Content-Security-Policy header that tells the browser to only run scripts from the same origin, which blocks injected inline scripts as a backup layer. And I added HttpOnly 
and SameSite=strict to the session cookie so JavaScript can't read it even if an XSS payload somehow slips through.

The limit is that output encoding only works for HTML contexts. If user input were ever placed inside a script block it would need different escaping.


V3 - Csrf


The credit transfer form was only protected by the session cookie, which the browser automatically sends with every request including ones triggered by other websites. So a malicious page could 
submit the transfer form on behalf of a logged-in victim without them knowing.

I made a page called csrf-poc.html with a hidden form pointing to the transfer route. When alice opened the page while logged into CampusSwap, the form auto-submitted and moved 100 credits to 
mallory without alice clicking anything or even seeing a form.

I fixed it by generating a random CSRF token when a user logs in and storing it in their session. The token gets embedded as a hidden field in the transfer form, and when the form is submitted the 
server checks that the token matches using a timing-safe comparison. A forged request from another site can't include the token because it can't read the page content from a different origin. I 
also already had SameSite=strict on the cookie from the V2 fix, which adds another layer of protection.

The limit is that this only protects the transfer route. Any other state-changing routes in the app would need their own CSRF checks added.
