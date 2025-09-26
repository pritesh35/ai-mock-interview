# AI Mock Interview Platform# React + TypeScript + Vite



An AI-powered mock interview platform built with React, TypeScript, and Vite. This application helps users practice interview skills with AI-generated questions and feedback.This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.



## FeaturesCurrently, two official plugins are available:



- 🤖 AI-powered interview questions generation- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react/README.md) uses [Babel](https://babeljs.io/) for Fast Refresh

- 🎥 Video recording for practice sessions- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

- 📊 Real-time feedback and analysis

- 🔐 Authentication with Clerk## Expanding the ESLint configuration

- 🎨 Modern UI with Tailwind CSS

- 📱 Responsive designIf you are developing a production application, we recommend updating the configuration to enable type aware lint rules:

- 🚀 Fast development with Vite

- Configure the top-level `parserOptions` property like this:

## Tech Stack

```js

- **Frontend:** React 18, TypeScriptexport default tseslint.config({

- **Build Tool:** Vite  languageOptions: {

- **Styling:** Tailwind CSS    // other options...

- **Authentication:** Clerk    parserOptions: {

- **AI:** Google Generative AI      project: ['./tsconfig.node.json', './tsconfig.app.json'],

- **Database:** Firebase      tsconfigRootDir: import.meta.dirname,

- **UI Components:** Radix UI    },

- **Icons:** Lucide React  },

})

## Getting Started```



### Prerequisites- Replace `tseslint.configs.recommended` to `tseslint.configs.recommendedTypeChecked` or `tseslint.configs.strictTypeChecked`

- Optionally add `...tseslint.configs.stylisticTypeChecked`

- Node.js (version 18 or higher)- Install [eslint-plugin-react](https://github.com/jsx-eslint/eslint-plugin-react) and update the config:

- npm or pnpm

```js

### Installation// eslint.config.js

import react from 'eslint-plugin-react'

1. Clone the repository:

```bashexport default tseslint.config({

git clone https://github.com/pritesh35/ai-mock-interview.git  // Set the react version

cd ai-mock-interview  settings: { react: { version: '18.3' } },

```  plugins: {

    // Add the react plugin

2. Install dependencies:    react,

```bash  },

npm install  rules: {

# or    // other rules...

pnpm install    // Enable its recommended rules

```    ...react.configs.recommended.rules,

    ...react.configs['jsx-runtime'].rules,

3. Set up environment variables:  },

Create a `.env` file in the root directory and add your configuration:})

```env```

VITE_CLERK_PUBLISHABLE_KEY=your_clerk_key
VITE_GOOGLE_AI_API_KEY=your_google_ai_key
# Add other required environment variables
```

4. Start the development server:
```bash
npm run dev
# or
pnpm dev
```

5. Open [http://localhost:5173](http://localhost:5173) in your browser.

## Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run lint` - Run ESLint
- `npm run preview` - Preview production build

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License.

## Author

**pritesh35** - [GitHub Profile](https://github.com/pritesh35)