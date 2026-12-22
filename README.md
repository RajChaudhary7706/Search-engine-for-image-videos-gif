# Media Search Engine (Images, Videos & GIFs)

A fast, responsive web application for searching and saving **photos**, **videos**, and **GIFs** from **Unsplash**, **Pexels**, and **Giphy** in one place. Built with React, Vite, Redux Toolkit, and Tailwind CSS.

## Features

- **Multi-Source Media Search**: Search high-resolution photos (Unsplash), stock videos (Pexels), and animated GIFs (Giphy) using a single search bar.
- **Tabbed Navigation**: Quickly switch between **Photos**, **Videos**, and **GIFs** results.
- **Saved Collections**: Bookmark favorite media items into a personal collection persisted in `localStorage`.
- **Manage Collection**: View saved items on the `/collection` page, remove individual items, or clear the collection.
- **Toast Notifications**: Instant feedback when adding or removing items from your collection.
- **Modern Dark UI**: Styled with Tailwind CSS v4.

## Tech Stack

- **Frontend**: React 19, Vite 7
- **State Management**: Redux Toolkit, React Redux
- **Routing**: React Router DOM v7
- **HTTP Client**: Axios
- **Styling**: Tailwind CSS v4 (`@tailwindcss/vite`)
- **Notifications**: React Toastify / React Hot Toast

## Getting Started

### Prerequisites

- Node.js (v18 or higher recommended)
- API keys from:
  - [Unsplash Developers](https://unsplash.com/developers)
  - [Pexels API](https://www.pexels.com/api/)
  - [Giphy Developers](https://developers.giphy.com/)

### Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd Search-engine-for-image-videos-gif
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file in the project root and add your API keys:
   ```env
   VITE_UNSPLASH_KEY=your_unsplash_access_key
   VITE_PEXELS_KEY=your_pexels_api_key
   VITE_GIPHY_API_KEY=your_giphy_api_key
   ```

4. Start the development server:
   ```bash
   npm run dev
   ```

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Starts the Vite development server |
| `npm run build` | Builds the app for production |
| `npm run preview` | Previews the production build locally |
| `npm run lint` | Runs ESLint across the project |

## Project Structure

```text
src/
├── api/
│   └── mediaApi.js          # API helpers for Unsplash, Pexels, and Giphy
├── components/
│   ├── CollectionCard.jsx   # Card component for saved media items
│   ├── Navbar.jsx           # Top navigation bar
│   ├── ResultCard.jsx       # Card component for search results
│   ├── ResultGrid.jsx       # Grid layout displaying search results
│   ├── SearchBar.jsx        # Search input component
│   └── Tabs.jsx             # Media type tabs (Photos / Videos / GIFs)
├── pages/
│   ├── CollectionPage.jsx   # Saved collection view (/collection)
│   └── Home.jsx             # Main search page (/)
├── redux/
│   ├── features/
│   │   ├── collectionSlice.js # Collection state & localStorage persistence
│   │   └── searchSlice.js     # Search query, active tab, results, loading/error state
│   └── store.js             # Redux store configuration
├── App.jsx                  # App routes and layout
├── index.css                # Global styles
└── main.jsx                 # Entry point
```

## License

This project is open source and available under the [MIT License](LICENSE).
