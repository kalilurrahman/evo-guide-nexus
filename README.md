# TechCurator

**TechCurator** is a comprehensive, curated hub for tech training resources and a glossary of essential technology terms. It is designed to help learners and professionals find high-quality learning materials and understand key concepts in the tech industry.

![TechCurator Home](docs/screenshots/home.png)

## 🌟 Features

### 📚 Resource Hub
-   **Curated Resources**: A vast collection of resources across various categories like AI, Cloud Computing, Cybersecurity, Data Science, and more.
-   **Advanced Filtering**: Filter resources by:
    -   **Category**: Frontend, Backend, DevOps, AI, etc.
    -   **Type**: Course, Article, Video, Book, Tool.
    -   **Pricing**: Free or Paid.
    -   **Learning Paths**: Structured paths for specific goals.
-   **Search**: Powerful search functionality to find resources by title, description, or tags.
-   **Sorting**: Sort resources by Rating, Difficulty, Provider, or Alphabetical order.
-   **Bookmarking**: Save your favorite resources for quick access.

### 📖 Tech Glossary
-   **Comprehensive Definitions**: A searchable dictionary of tech terms and acronyms.
-   **Categorized Terms**: Terms are organized by categories like Cloud, AI, Dev, Security, etc.
-   **Sorting**: Sort terms A-Z, Z-A, or by Category.

![TechCurator Glossary](docs/screenshots/glossary.png)

## 🛠️ Tech Stack

This project is built using modern web technologies for performance and scalability:

-   **Frontend Framework**: [React](https://react.dev/)
-   **Build Tool**: [Vite](https://vitejs.dev/)
-   **Language**: [TypeScript](https://www.typescriptlang.org/)
-   **Styling**: [Tailwind CSS](https://tailwindcss.com/)
-   **UI Components**: [shadcn/ui](https://ui.shadcn.com/)
-   **Routing**: [React Router](https://reactrouter.com/)
-   **Icons**: [Lucide React](https://lucide.dev/)
-   **Animations**: [Framer Motion](https://www.framer.com/motion/)
-   **State Management**: React Context & Hooks (e.g., `useBookmarks`)
-   **Data Fetching**: [TanStack Query](https://tanstack.com/query/latest) (React Query)

## 📂 Project Structure

```
.
├── src/
│   ├── components/     # UI Components (Header, Hero, Cards, etc.)
│   ├── data/           # Static data files (resources, glossary terms)
│   ├── hooks/          # Custom React hooks (useBookmarks, use-toast)
│   ├── lib/            # Utility functions
│   ├── pages/          # Application routes (Index, Glossary)
│   ├── test/           # Tests
│   ├── App.tsx         # Main App component
│   └── main.tsx        # Entry point
├── public/             # Static assets
├── docs/               # Documentation & Screenshots
└── ...config files
```

## 🚀 Getting Started

### Prerequisites

-   Node.js & npm installed - [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating)

### Installation

1.  Clone the repository:
    ```sh
    git clone <YOUR_GIT_URL>
    cd <YOUR_PROJECT_NAME>
    ```

2.  Install dependencies:
    ```sh
    npm install
    ```

3.  Start the development server:
    ```sh
    npm run dev
    ```

4.  Open your browser and visit `http://localhost:8080` (or the port shown in your terminal).

## 🤝 Contributing

Contributions are welcome! If you'd like to improve the resource list or add glossary terms:

1.  Fork the repository.
2.  Create a new branch (`git checkout -b feature/AmazingFeature`).
3.  Commit your changes (`git commit -m 'Add some AmazingFeature'`).
4.  Push to the branch (`git push origin feature/AmazingFeature`).
5.  Open a Pull Request.

## 📄 License

This project is open source and available under the MIT License.

---

## Lovable Project Info

This project was originally bootstrapped with [Lovable](https://lovable.dev).

**URL**: https://lovable.dev/projects/REPLACE_WITH_PROJECT_ID

### How can I edit this code?

There are several ways of editing your application.

**Use Lovable**

Simply visit the [Lovable Project](https://lovable.dev/projects/REPLACE_WITH_PROJECT_ID) and start prompting.

Changes made via Lovable will be committed automatically to this repo.

**Use your preferred IDE**

If you want to work locally using your own IDE, you can clone this repo and push changes. Pushed changes will also be reflected in Lovable.

**Edit a file directly in GitHub**

- Navigate to the desired file(s).
- Click the "Edit" button (pencil icon) at the top right of the file view.
- Make your changes and commit the changes.

**Use GitHub Codespaces**

- Navigate to the main page of your repository.
- Click on the "Code" button (green button) near the top right.
- Select the "Codespaces" tab.
- Click on "New codespace" to launch a new Codespace environment.
- Edit files directly within the Codespace and commit and push your changes once you're done.

### How can I deploy this project?

Simply open [Lovable](https://lovable.dev/projects/REPLACE_WITH_PROJECT_ID) and click on Share -> Publish.

### Can I connect a custom domain to my Lovable project?

Yes, you can!

To connect a domain, navigate to Project > Settings > Domains and click Connect Domain.

Read more here: [Setting up a custom domain](https://docs.lovable.dev/features/custom-domain#custom-domain)
