Moving Planner

HOW TO USE IT

1. Open the index.html file by double-clicking it. It will launch in your web browser and works completely offline without an internet connection.
2. To add a task, type its name in the input field and click "+ Add Task" or press Enter.
3. Tick the checkbox next to a task when it is completed. The task will be crossed out automatically.
4. Click the "×" button next to any task to delete it.
5. Follow the live countdown to see the remaining days, hours, minutes, and seconds until Saturday, January 16, 2027, at 08:00 AM.
6. Check the progress bar to see the percentage of completed tasks compared to all tasks.
7. All tasks and their completion statuses are automatically saved in your browser's localStorage, so they remain available when you reopen the application on the same browser and device.

WHAT I HAD TO ASK THE AI TO FIX

- Mobile Responsiveness: The countdown boxes and task input buttons were too crowded on narrow screens. I asked the AI to adjust the CSS using responsive layouts and media queries to prevent overlapping and horizontal scrolling on mobile devices (375px screens).
- Offline Functionality: I asked the AI to remove all external dependencies, including online fonts, CSS frameworks, and JavaScript libraries, and place all CSS and JavaScript directly inside the HTML file.
- Progress Calculation: I asked the AI to handle the empty task list correctly, ensuring the progress percentage displays 0% instead of NaN% when all tasks are deleted.
- Data Persistence: I asked the AI to implement localStorage properly so that added tasks and their completion statuses are automatically saved and restored after closing and reopening the browser.
