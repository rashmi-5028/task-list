# Test note: small task list

**Ordinary case:** I added three tasks, deleted one, then refreshed the page. The two remaining tasks came back after the refresh.

**Boundary case:** I tried to add a blank task (only spaces). The app showed "Please type a task before adding." and did not add anything. I also added `<b>html test</b>` and it showed as plain text, because the code uses textContent and not HTML.

**One decision:** I call save() after every add and delete, so the saved list always matches what is on the screen.

**One thing I learned:** I learned that the browser can save data with localStorage, so my tasks are still there after I refresh the page. I also learned to check for blank input before adding a task.
