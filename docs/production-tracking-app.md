# Tracking every part on the factory floor: a production item tracking app

On a factory floor, a single part can pass through several stations before it ships. If nobody records which steps are done, it's easy to skip one, do one twice, or lose track of where an order stands. This project is a simple web app that keeps that record.

## The case

In my Systems Analysis and Design course at Loyola Marymount University, each team worked on a semester-long case for a fictional manufacturer, Pacific Precision Manufacturing. My team, Group 7, covered inventory and quality control. We designed a Production Item Tracking app: every item gets a barcode, and operators record each production step as they start and finish it.

## How it works

- An operator signs in with a PIN and chooses their name.
- They scan or type an item's barcode (like PO7-201-001) and see its production order, the product, and every step on its route through the factory.
- They press Start when they begin a step and Finish when they're done.
- The server enforces the rules, not the screen: a step can't start until the one before it is finished, it can't be started twice, and it can't be finished unless it was started.
- Each operator is assigned to one operation. If they try to record a different one, the app warns them and blocks it. To switch, they send a change request that a supervisor approves or denies.

![An item looked up by barcode, showing its order and routing steps](item-lookup.png)

![Step 10 completed; Step 20 blocked because the operator is assigned to a different operation](business-rule.png)

## My part

Our team built the app together on MySQL. For my individual deployment, I:

- Built the database in Supabase (PostgreSQL): 18 tables based on our team's entity-relationship diagram, loaded with our group's orders, 11 employees, and 20 barcoded items
- Moved the app from MySQL to PostgreSQL without changing its screens or rules
- Deployed it on Vercel, with the database password stored only on the server and never sent to the browser
- Tested it end to end, checking in a database tool (DBeaver) that each Start and Finish created and updated the right record

One setup problem worth mentioning: the first deployment couldn't log in to the database, even though the same password worked in DBeaver. The single connection string wasn't passing the password correctly, so I split it into separate settings for host, user, and password, and the connection worked.

## The bug the automated test missed

I checked the app with WAVE, an automated accessibility tool, and it found 0 errors. Then I tried using the app with only a keyboard, the way someone who can't use a mouse would.

That's where it broke. The "Choose your name" dropdown applied an employee the moment its value changed. On Windows, pressing Down Arrow on the dropdown changes its value, so one press instantly signed in as the first name on the list, Alex Rivera, before a keyboard user could reach their own name. That fails an accessibility rule called WCAG 3.2.2 (On Input): changing a setting shouldn't trigger a big change on its own. It also meant someone could record work under another person's name.

The fix: the arrow keys now only highlight a name, and a separate Continue button applies it. After Continue, the cursor moves straight to the barcode field. I retested using only the keyboard (Tab, arrow keys, Enter), and WAVE still showed 0 errors.

![The dropdown with a name highlighted and the new Continue button, with WAVE showing 0 errors](accessibility-fix.png)

## What I learned

Passing an automated check isn't the same as working for everyone. WAVE was right that nothing in the page's code was broken in a way it could detect, but the only way to find this problem was to use the app the way a real person would. The same idea applies on the factory floor: rules like "finish this step before starting the next" belong on the server, where nobody can skip them by accident.

*Built for ISBA 3720, Systems Analysis and Design, at Loyola Marymount University. Pacific Precision Manufacturing is a fictional company used for the course case.*
