## React Essentials

This project is a small React application used to practice and demonstrate **core React concepts** such as components, props, state, and composition. It was created using a modern tooling setup (Vite + React) on Windows.

### Features

- **Component-based structure**: Reusable UI pieces like `Examples` and `TabButton`.
- **React fundamentals**: Showcases props, composition, conditional rendering, and basic state handling.
- **Modern tooling**: Fast dev server, hot module replacement, and optimized production builds.

### Getting Started

- **Install dependencies**:

```bash
npm install
```

- **Run the development server**:

```bash
npm run dev
```

Then open the URL shown in the terminal (usually `http://localhost:5173`) in your browser.

### Available Scripts

- **`npm run dev`**: Start the development server.
- **`npm run build`**: Create an optimized production build.
- **`npm run preview`**: Preview the production build locally.

> If your `package.json` has additional scripts, you can extend this list later.

### Project Structure (high-level)

- `src/`
  - `main.jsx`: React entry point that mounts the root component.
  - `App.jsx`: Root application component and layout.
  - `components/`: Shared UI components like `Examples` and `TabButton`.

### How to Use This Project

- Explore and modify the components in `src/components/` to experiment with:
  - Passing props
  - Handling events
  - Conditional rendering
  - Mapping lists to JSX
- Add new components or routes as you learn more React concepts.

### Notes

- This project is intended as a **learning playground**, so feel free to break things, experiment, and refactor often.
- You can update this `README` at any time to document new components or patterns you add.
