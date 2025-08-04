# 3D Portfolio Website

This is a modern, interactive 3D portfolio website built with React, Three.js (via @react-three/fiber), and Framer Motion. It features animated sections, a contact form with EmailJS integration, and immersive 3D visuals.

## Features

- **3D Hero Section:** Uses Three.js for animated backgrounds and interactive 3D models.
- **Responsive Design:** Looks great on all devices.
- **Animated Transitions:** Smooth section transitions with Framer Motion.
- **Contact Form:** EmailJS-powered, no backend required.
- **Component-Based:** Clean, modular React codebase.
- **Custom Canvas Elements:** Includes Earth and Stars 3D canvases.

## Tech Stack

- [React](https://react.dev/)
- [@react-three/fiber](https://docs.pmnd.rs/react-three-fiber/getting-started/introduction)
- [@react-three/drei](https://docs.pmnd.rs/drei/introduction)
- [Framer Motion](https://www.framer.com/motion/)
- [EmailJS](https://www.emailjs.com/)

## Getting Started

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Set up EmailJS:**
   - Create a free [EmailJS](https://www.emailjs.com/) account.
   - Add your service ID, template ID, and public key to a `.env` file:
     ```
     VITE_EMAILJS_SERVICE_ID=your_service_id
     VITE_EMAILJS_TEMPLATE_ID=your_template_id
     VITE_EMAILJS_PUBLIC_KEY=your_public_key
     ```

3. **Run the app:**
   ```bash
   npm run dev
   ```

## File Structure

- `src/components/` — Main UI components (Hero, About, Contact, etc.)
- `src/components/canvas/` — 3D canvas elements (Earth, Stars)
- `src/utils/` — Animation helpers
- `src/HOC/` — Higher-order components

