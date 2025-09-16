# Interactive 3D Web Showcase 🚀

**[View Live Demo](https://farhanisme.github.io/web-landing-profile-3d-spline/)**

This project is a modern, single-page web showcase designed to demonstrate a seamless fusion of core web technologies and interactive 3D graphics. The landing page features a clean, responsive layout built with HTML5 and CSS3, but its centerpiece is a dynamic 3D object created with **Spline**.

The highlight of this showcase is the user interaction: the embedded 3D model is not static but actively **tracks the user's cursor movement**, creating an engaging and immersive experience that bridges the gap between traditional web design and interactive art.

![Project Showcase](result.png)

---

## ✨ Key Features

-   **Interactive 3D Element**: A live-rendered 3D object from Spline that follows the cursor, providing immediate visual feedback to the user.
-   **Fully Responsive Design**: The layout fluidly adapts to different screen sizes, from large desktops to tablets and mobile devices, using CSS Media Queries.
-   **Modern CSS Styling**: Utilizes modern CSS techniques like **Flexbox** for layout, custom animations with `@keyframes`, and subtle hover transitions for a polished user interface.
-   **Clean & Minimalist Aesthetic**: A dark-themed, minimalist design that puts the focus on the content and the interactive 3D element.
-   **No Backend Required**: A pure front-end project that runs directly in any modern browser without the need for a server.

---

## 🛠️ Technologies Used

-   **HTML5**: For the semantic structure of the page.
-   **CSS3**: For all styling, layout, animations, and responsiveness.
    -   Flexbox
    -   Keyframe Animations
    -   Media Queries
-   **Spline**: A 3D design tool used to create and export the interactive 3D scene.
-   **Spline Viewer JS**: The JavaScript module that renders and controls the Spline scene in the browser.

---

## 🚀 Getting Started

To run this project on your local machine, follow these simple steps:

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/Farhanisme/web-landing-profile-3d-spline.git](https://github.com/Farhanisme/web-landing-profile-3d-spline.git)
    ```
2.  **Navigate to the project directory:**
    ```bash
    cd web-landing-profile-3d-spline
    ```
3.  **Open the HTML file:**
    Simply open the `index.html` file in your favorite web browser (like Chrome, Firefox, or Edge). No web server or special setup is required.

---

## 💡 Code Highlights

This project, while appearing simple, utilizes several key modern web techniques.

### 1. Integrating the Spline 3D Viewer
The interactive 3D element is embedded with just two lines of HTML. The `<spline-viewer>` tag acts as the container, and the `<script>` tag imports the necessary JavaScript module to render and control the scene.

```html
<spline-viewer class="robot-3d" url="[https://prod.spline.design/DXCnx6qHLcSyW1WF/scene.splinecode](https://prod.spline.design/DXCnx6qHLcSyW1WF/scene.splinecode)"></spline-viewer>

<script type="module" src="[https://unpkg.com/@splinetool/viewer@1.10.57/build/spline-viewer.js](https://unpkg.com/@splinetool/viewer@1.10.57/build/spline-viewer.js)"></script>
```

### 2. Responsive Design with Media Queries
The CSS uses `@media` queries to ensure a great user experience on all devices. For example, the navigation menu is hidden on smaller screens to save space, and the layout of the 3D object and content is adjusted for tablet and mobile views.

```css
/* Mobile responsive adjustments */
@media (max-width: 768px) {
    nav {
        display: none; /* Hides the main navigation on mobile */
    }
    
    .content {
        margin-top: 25rem; /* Adjusts content position */
    }

    .robot-3d {
        scale: 0.5; /* Scales down the 3D object */
        top: -25%;
    }
}
```

### 3. Animated Gradient UI Element
The "Annyeong!" tag features a subtle, animated gradient created with pure CSS. The background is a large linear gradient that shifts its position over time using a `@keyframes` animation, creating a modern, shimmering effect.

```css
.tag-box {
    background: linear-gradient(to right, #656565, #7f42a7, #6600c5, #5300a0, #757575, #656565);
    background-size: 200%;
    animation: animation-gradient 2.5s linear infinite;
}

@keyframes animation-gradient {
    to {
        background-position: 200%;
    }
}
```