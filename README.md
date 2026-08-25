Frontend Mentor - Healthy Restaurant Landing Page Solution
This is my UI Challenge 6 - Healthy Restaurant Landing Page. The project was built using React, TypeScript, and Vite, demonstrating responsive design, component-based architecture, and interactive UI elements.

Overview
The Challenge
Users should be able to:

View the optimal layout for the site depending on their device's screen size
See hover states for all interactive elements on the page
Toggle the hamburger menu on mobile devices
Navigate between different sections (Home, Menu, Pages, Blog, Contact Us)
Interact with sign in, learn more, location, and shopping cart buttons
Browse featured menu items in the product section
View content sections highlighting benefits and features
Screenshot
Restaurant Landing Page Preview
Landing Page Preview

Links
Solution URL: https://github.com/Sharon-Mashai/ui-challenge6.git
Live Site URL: https://ui-challenge6-6ry1.vercel.app/
Getting Started
Follow these instructions to run the project locally.

Prerequisites
Before you begin, ensure you have the following installed:

Node.js (v18 or later recommended)
npm (comes with Node.js)
You can verify your installation by running:

node -v
npm -v
Installation
1. Clone the repository
git clone https://github.com/Sharon-Mashai/ui-challenge6.git
2. Navigate to the project directory
cd ui-challenge6
3. Install dependencies
npm install
Running the Application
Start the development server:

npm run dev
Vite will start the application and display something similar to:

Local: http://localhost:5173
Open the URL in your browser to view the application.

The application supports Hot Module Replacement (HMR), meaning changes are reflected instantly without refreshing the browser.

Building for Production
To create an optimized production build, run:

npm run build
The production files will be generated in the dist folder.

Previewing the Production Build
To preview the production build locally:

npm run preview
My Process
Built With
React 19
TypeScript
Vite
Hugeicons React Library
CSS3
Flexbox
Responsive Design
Component-Based Architecture
What I Learned
While working on this project, I learned how to:

Structure a React application with reusable components
Implement a responsive navigation bar with a hamburger menu toggle using React useState
Handle button click events and display interactive alerts
Import and use custom images and icon libraries in React components
Create a multi-section landing page with smooth navigation anchors
Build product cards with reusable component patterns
Style responsive layouts that adapt to mobile, tablet, and desktop screens
Manage application state for UI elements like the mobile menu
Example of the hamburger toggle state used:

const [open, setOpen] = useState(false);
const toggleHumburger = () => setOpen(prev => !prev);
Continued Development
In future projects, I would like to improve my skills in:

Advanced React patterns (Context API, Redux, custom hooks)
TypeScript advanced types and generics
CSS animations and transitions for richer user interactions
Accessibility best practices (ARIA attributes, keyboard navigation)
Form handling and validation in React
Backend integration for dynamic content
Useful Resources
React Documentation - Comprehensive guide for React concepts
TypeScript Handbook - Official TypeScript learning resources
Vite Docs - Fast build tool and dev server documentation
Hugeicons - Icon library used for navigation and UI elements
Frontend Mentor - For realistic front-end development challenges
Author
Sharon Mashai

GitHub: https://github.com/Sharon-Mashai
Acknowledgments
Thanks to Frontend Mentor and UI Challenge platforms for providing realistic projects that help developers practice and improve their front-end development skills.