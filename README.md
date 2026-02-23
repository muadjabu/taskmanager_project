📝 Task Manager Interactive Dashboard
A sleek, responsive, and functional Task Management dashboard. This project features a real-time task board where users can add tasks, track statuses, and view live productivity statistics.

🌟 Key Features
Dynamic Task Tracking: Add new tasks and instantly see them appear on the "Task Board."

Live Statistics: The dashboard automatically updates counts for Total Tasks, Completed, and Pending items.

Responsive Layout: Uses Tailwind CSS Flex and Grid to ensure the dashboard looks great on mobile, tablets, and desktops.

Clean Navigation: A persistent sidebar and a gradient-styled header for a premium "SaaS" feel.

Interactive UI: Hover effects on buttons and cards, plus a mobile-friendly profile dropdown.

🛠️ Technical Stack
Frontend: HTML5, Tailwind CSS (via CDN)

Icons: Iconify & SVG

Logic: Vanilla JavaScript (for task manipulation and state management)

Avatars: Pravatar API

📂 Project Structure
Plaintext
/
├── index.html          # Main Dashboard file (includes JS logic)
├── task.html           # Dedicated tasks view
├── dashboard.html      # Overview file
└── README.md           # Documentation
🚀 How to Use
Open the App: Launch index.html in any web browser.

Add a Task: * Enter a title in the "Add Task" input.

Select the status (Pending or Completed).

Click the Add Task button.

Monitor Stats: Watch the top four status cards update automatically as you add more tasks.

💡 JavaScript Logic Breakdown
The project uses a central addTask() function to handle the application state:

DOM Selection: Grabs values from taskInput and statusInput.

Element Creation: Dynamically generates a new div for the task board with Tailwind styling.

Counter Updates: Increments the numeric values in the stat cards based on the status selected.

👤 Author
mwadjabu ntacyizankimana/Handle Frontend CAT  — 2026