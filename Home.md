**## Welcome to the real-estate-finder wiki!**


# Real Estate Finder DEMO - DOCUMENTATION

**By Koen Bulcke**  

---

## Context and Objectives

As part of the **C1617 : Frameworks JavaScript** course (LLLC, CSL), the final project aims to develop a web application that:

- Demonstrates use of **functional components** in React.  
- Manages local state with **useState** and asynchronous calls with **useEffect**.  
- Implements **routing** using React Router (at least 3 routes).  
- Connects to a **REST API** (JSON-Server) for full **CRUD** functionality.  
- Builds **forms** to add and edit property listings.  
- Provides a **responsive interface** using **Tailwind CSS**.  
- Uses a reusable **Layout** component (`Layout.jsx`) for the overall structure.  
- Shows **user feedback** (loading indicators, error messages, success messages).

The chosen subject is a **real estate search and listing site** (houses, apartments, garages) for the Luxembourg market.

---

## Project Structure

```
final-project/
├── index.html
├── package.json
├── tailwind.config.js
├── postcss.config.js
├── vite.config.js
├── db.json
├── .gitignore
└── src/
    ├── main.jsx
    ├── index.css
    ├── App.jsx
    ├── components/
    │   ├── Layout.jsx
    │   ├── NavBar.jsx
    │   ├── HeroBanner.jsx
    │   ├── InfoCard.jsx
    │   ├── InfoSection.jsx
    │   ├── Spinner.jsx
    │   ├── PropertyList.jsx
    │   └── PropertyListItem.jsx
    └── pages/
        ├── HomePage.jsx
        ├── PropertiesPage.jsx
        ├── AddProperty.jsx
        ├── EditProperty.jsx
        ├── PropertyDetail.jsx
        ├── About.jsx
        ├── Contact.jsx
        └── NotFoundPage.jsx
```

---

## 1. Configuration and Tools

- **Vite**  
  - Fast bundler and dev server for React.  
  - Script in `package.json`:  
    ```json
    "dev": "vite"
    ```
  - Local start: `npm run dev` → http://localhost:5173  

- **JSON-Server**  
  - Simulates a REST API from `db.json`.  
  - Script:  
    ```json
    "server": "json-server --watch db.json --port 8000"
    ```
  - Endpoint: http://localhost:8000/properties  

- **Concurrently**  
  - Runs Vite and JSON-Server in parallel:  
    ```json
    "start": "concurrently "npm run server" "npm run dev""
    ```

- **Dependencies**  
  - `react`, `react-dom`, `react-router-dom`  
  - `tailwindcss`, `postcss`, `autoprefixer`  
  - `react-spinners`, `prop-types`  

- **DevDependencies**  
  - `vite`, `@vitejs/plugin-react`, `json-server`, `eslint`, `eslint-plugin-react`, `eslint-plugin-react-hooks`, `eslint-plugin-security`, `concurrently`  

- **Tailwind Configuration** (`tailwind.config.js`)  
  - Specifies purge paths and any customizations.

- **PostCSS Configuration** (`postcss.config.js`)  
  - Loads `tailwindcss` and `autoprefixer`.

- **Vite Configuration** (`vite.config.js`)  
  - Uses `@vitejs/plugin-react` for JSX support and Fast Refresh.

---

## 2. Entry Point

### `index.html`
```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Real Estate Finder</title>
    <script type="module" src="/src/main.jsx"></script>
  </head>
  <body class="bg-gray-50">
    <div id="root"></div>
  </body>
</html>
```
- Contains the `<div id="root"></div>` where React will mount the app.  
- Loads `main.jsx` as a module.

### `src/main.jsx`
```jsx
import React from 'react';
import ReactDOM from 'react-dom/client';
import { BrowserRouter } from 'react-router-dom';
import App from './App.jsx';
import './index.css';

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <BrowserRouter>
      <App />
    </BrowserRouter>
  </React.StrictMode>
);
```
- Initializes the React application.  
- Wraps `<App />` in `<BrowserRouter>` to enable client-side routing.

---

## 3. Architecture & Routing

### `src/App.jsx`
```jsx
import React from 'react';
import { Routes, Route } from 'react-router-dom';
import Layout from './components/Layout.jsx';
import HomePage from './pages/HomePage.jsx';
import PropertiesPage from './pages/PropertiesPage.jsx';
import AddProperty from './pages/AddProperty.jsx';
import EditProperty from './pages/EditProperty.jsx';
import PropertyDetail from './pages/PropertyDetail.jsx';
import About from './pages/About.jsx';
import Contact from './pages/Contact.jsx';
import NotFoundPage from './pages/NotFoundPage.jsx';

/**
 * <App /> defines all routes for the application.
 * The parent route ("/") renders <Layout />, which contains NavBar and <Outlet />.
 * Child routes are rendered inside <Outlet />.
 */
function App() {
  return (
    <Routes>
      <Route path="/" element={<Layout />}>
        <Route index element={<HomePage />} />
        <Route path="properties" element={<PropertiesPage />} />
        <Route path="add" element={<AddProperty />} />
        <Route path="edit/:id" element={<EditProperty />} />
        <Route path="property/:id" element={<PropertyDetail />} />
        <Route path="about" element={<About />} />
        <Route path="contact" element={<Contact />} />
        <Route path="*" element={<NotFoundPage />} />
      </Route>
    </Routes>
  );
}

export default App;
```
- Uses **React Router v6+**.  
- `<Layout />` wraps NavBar and `<Outlet />` for child pages.

---

## 4. Reusable Components

### 4.1 `src/components/Layout.jsx`
```jsx
import React from 'react';
import { Outlet } from 'react-router-dom';
import NavBar from './NavBar.jsx';

/**
 * Layout.jsx
 * - Parent component for all pages.
 * - Always displays <NavBar /> and places child page in <Outlet />.
 */
function Layout() {
  return (
    <div>
      <NavBar />
      <main>
        <Outlet />
      </main>
    </div>
  );
}

export default Layout;
```
- Provides a common layout with navigation.

### 4.2 `src/components/NavBar.jsx`
```jsx
import React from 'react';
import { NavLink } from 'react-router-dom';

/**
 * NavBar.jsx
 * - Fixed navigation bar at the top.
 * - Uses <NavLink> to apply active styling for current route.
 */
function NavBar() {
  return (
    <nav className="bg-red-600 text-white shadow-md">
      <div className="container mx-auto flex items-center justify-between py-3 px-4">
        <NavLink to="/" className="flex items-center space-x-2">
          <span className="text-3xl">🏡</span>
          <span className="text-2xl font-bold">Real Estate Finder</span>
        </NavLink>
        <div className="flex space-x-3">
          <NavLink
            to="/"
            end
            className={({ isActive }) =>
              `px-4 py-2 rounded text-sm font-medium ${
                isActive ? 'bg-black text-white' : 'bg-red-500 text-white hover:bg-red-700'
              }`
            }
          >
            Home
          </NavLink>
          <NavLink
            to="/properties"
            className={({ isActive }) =>
              `px-4 py-2 rounded text-sm font-medium ${
                isActive ? 'bg-black text-white' : 'bg-red-500 text-white hover:bg-red-700'
              }`
            }
          >
            Listings
          </NavLink>
          <NavLink
            to="/add"
            className={({ isActive }) =>
              `px-4 py-2 rounded text-sm font-medium ${
                isActive ? 'bg-black text-white' : 'bg-red-500 text-white hover:bg-red-700'
              }`
            }
          >
            Add Listing
          </NavLink>
          <NavLink
            to="/about"
            className={({ isActive }) =>
              `px-4 py-2 rounded text-sm font-medium ${
                isActive ? 'bg-black text-white' : 'bg-red-500 text-white hover:bg-red-700'
              }`
            }
          >
            About
          </NavLink>
          <NavLink
            to="/contact"
            className={({ isActive }) =>
              `px-4 py-2 rounded text-sm font-medium ${
                isActive ? 'bg-black text-white' : 'bg-red-500 text-white hover:bg-red-700'
              }`
            }
          >
            Contact
          </NavLink>
        </div>
      </div>
    </nav>
  );
}

export default NavBar;
```
- Links for navigating between pages.

### 4.3 `src/components/HeroBanner.jsx`
```jsx
import React from 'react';

/**
 * HeroBanner.jsx
 * - Red banner at the top of the homepage.
 * - Responsive title and subtitle, centered.
 */
function HeroBanner() {
  return (
    <section className="bg-red-600 text-white">
      <div className="container mx-auto text-center py-12 px-4">
        <h1 className="text-4xl md:text-5xl font-extrabold mb-2">
          Find Your New Home
        </h1>
        <p className="text-lg md:text-xl">Browse the best real estate listings</p>
      </div>
    </section>
  );
}

export default HeroBanner;
```
- Used on the homepage for a strong visual.

### 4.4 `src/components/InfoCard.jsx`
```jsx
import React from 'react';
import PropTypes from 'prop-types';

/**
 * InfoCard.jsx
 * - Creates a card with a configurable background color.
 * - Uses props.children to render nested content.
 */
function InfoCard(props) {
  return (
    <div className={`${props.bgColor} rounded-lg shadow-md p-6`}>
      {props.children}
    </div>
  );
}

InfoCard.propTypes = {
  bgColor: PropTypes.string,
  children: PropTypes.node,
};

InfoCard.defaultProps = {
  bgColor: 'bg-gray-100',
};

export default InfoCard;
```
- A simple, reusable card container.

### 4.5 `src/components/InfoSection.jsx`
```jsx
import React from 'react';
import InfoCard from './InfoCard.jsx';
import { Link } from 'react-router-dom';

/**
 * InfoSection.jsx
 * - Displays two InfoCard side by side (one for buyers, one for sellers).
 * - Uses a responsive grid (md:grid-cols-2).
 */
function InfoSection() {
  return (
    <section className="container mx-auto py-8 px-4">
      <div className="grid gap-6 md:grid-cols-2">
        <InfoCard bgColor="bg-gray-100">
          <h2 className="text-xl font-bold mb-2">For Buyers</h2>
          <p className="text-gray-700 mb-4">
            Discover the best real estate listings and find your dream home today.
          </p>
          <Link
            to="/properties"
            className="inline-block bg-red-600 text-white px-4 py-2 rounded hover:bg-red-700 transition-colors text-sm font-medium"
          >
            Browse Listings
          </Link>
        </InfoCard>
        <InfoCard bgColor="bg-red-100">
          <h2 className="text-xl font-bold mb-2">For Sellers</h2>
          <p className="text-gray-700 mb-4">
            Post your listing in minutes and reach thousands of potential buyers.
          </p>
          <Link
            to="/add"
            className="inline-block bg-red-600 text-white px-4 py-2 rounded hover:bg-red-700 transition-colors text-sm font-medium"
          >
            Add a Listing
          </Link>
        </InfoCard>
      </div>
    </section>
  );
}

export default InfoSection;
```
- Encourages users to browse or add listings.

### 4.6 `src/components/Spinner.jsx`
```jsx
import React from 'react';
import PropTypes from 'prop-types';
import { ClipLoader } from 'react-spinners';

/**
 * Spinner.jsx
 * - Displays a centered loader (ClipLoader) with customizable color, size, and loading boolean.
 */
function Spinner(props) {
  return (
    <div className="flex items-center justify-center py-8">
      <ClipLoader color={props.color} size={props.size} loading={props.loading} />
    </div>
  );
}

Spinner.propTypes = {
  color: PropTypes.string,
  size: PropTypes.number,
  loading: PropTypes.bool,
};

Spinner.defaultProps = {
  color: '#dc2626',
  size: 50,
  loading: true,
};

export default Spinner;
```
- Indicates loading of asynchronous data.

### 4.7 `src/components/PropertyList.jsx`
```jsx
import React from 'react';
import PropTypes from 'prop-types';

/**
 * PropertyList.jsx
 * - Displays a section with a title and a grid of child cards (props.children).
 * - Used for listing property cards.
 */
function PropertyList(props) {
  return (
    <section className="container mx-auto py-6 px-4">
      <h2 className="text-3xl font-bold text-red-600 mb-6">{props.title}</h2>
      <div className="grid gap-6 md:grid-cols-3">{props.children}</div>
    </section>
  );
}

PropertyList.propTypes = {
  title: PropTypes.string.isRequired,
  children: PropTypes.node.isRequired,
};

export default PropertyList;
```
- Reused on homepage and listings page.

### 4.8 `src/components/PropertyListItem.jsx`
```jsx
import React, { useState } from 'react';
import { Link } from 'react-router-dom';
import PropTypes from 'prop-types';

/**
 * PropertyListItem.jsx
 * - Displays a single property card:
 *   • Title
 *   • Location
 *   • Price (formatted)
 *   • Truncated or full description with toggle
 *   • “View Details” button links to /property/:id
 */
function PropertyListItem(props) {
  const [isExpanded, setIsExpanded] = useState(false);
  const toggleExpand = () => setIsExpanded(prev => !prev);
  const truncated = props.property.description.substring(0, 100) + '…';

  return (
    <div className="flex flex-col bg-white rounded-lg shadow-md hover:shadow-xl overflow-hidden">
      <div className="bg-red-600 p-4">
        <h3 className="text-lg font-semibold text-white">{props.property.title}</h3>
      </div>
      <div className="flex-grow p-4 space-y-2">
        <p className="text-gray-700">📍 {props.property.location}</p>
        <p className="text-red-600 font-bold">
          €{Number(props.property.price).toLocaleString()}
        </p>
        <p className="text-gray-600 text-sm">
          {isExpanded ? props.property.description : truncated}
          <button
            onClick={toggleExpand}
            className="ml-1 text-red-600 font-medium hover:underline focus:outline-none"
          >
            {isExpanded ? 'Less' : 'More'}
          </button>
        </p>
      </div>
      <div className="p-4 bg-gray-50">
        <Link
          to={`/property/${props.property.id}`}
          className="inline-block bg-red-600 text-white px-4 py-2 rounded hover:bg-red-700 transition-colors text-sm font-medium"
        >
          View Details
        </Link>
      </div>
    </div>
  );
}

PropertyListItem.propTypes = {
  property: PropTypes.shape({
    id: PropTypes.oneOfType([PropTypes.number, PropTypes.string]).isRequired,
    title: PropTypes.string.isRequired,
    location: PropTypes.string.isRequired,
    price: PropTypes.oneOfType([PropTypes.number, PropTypes.string]).isRequired,
    description: PropTypes.string.isRequired,
  }).isRequired,
};

export default PropertyListItem;
```
- Each card toggles between truncated and full description.

---

## 5. Pages & Business Logic

### 5.1 `src/pages/HomePage.jsx`
```jsx
import React, { useEffect, useState } from 'react';
import HeroBanner from '../components/HeroBanner.jsx';
import InfoSection from '../components/InfoSection.jsx';
import PropertyList from '../components/PropertyList.jsx';
import PropertyListItem from '../components/PropertyListItem.jsx';
import Spinner from '../components/Spinner.jsx';

/**
 * HomePage.jsx
 * - Route: '/'
 * - Fetches all properties (GET /properties).
 * - Sorts by id descending, takes the first 3.
 * - Displays HeroBanner, InfoSection, then 3 PropertyListItem cards.
 * - Manages loading and error states.
 */
function HomePage() {
  const [properties, setProperties] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    fetch("http://localhost:8000/properties")
      .then((res) => {
        if (!res.ok) throw new Error("Fetch error");
        return res.json();
      })
      .then((data) => {
        const sortedDesc = [...data].sort((a, b) => b.id - a.id);
        setProperties(sortedDesc.slice(0, 3));
        setLoading(false);
      })
      .catch((err) => {
        console.error(err);
        setError(err.message);
        setLoading(false);
      });
  }, []);

  if (loading) {
    return (
      <div className="container mx-auto py-8 px-4 text-center">
        <Spinner color="#dc2626" size={60} loading={true} />
        <p>Loading recent listings…</p>
      </div>
    );
  }
  if (error) {
    return (
      <div className="container mx-auto py-8 px-4 text-center">
        <p className="text-red-600">Error: {error}</p>
      </div>
    );
  }

  return (
    <div>
      <HeroBanner />
      <InfoSection />
      <PropertyList title="Recent Listings">
        {properties.map((property) => (
          <PropertyListItem key={property.id} property={property} />
        ))}
      </PropertyList>
    </div>
  );
}

export default HomePage;
```
- Displays the three most recent property listings.

### 5.2 `src/pages/PropertiesPage.jsx`
```jsx
import React, { useEffect, useState } from 'react';
import PropertyList from '../components/PropertyList.jsx';
import PropertyListItem from '../components/PropertyListItem.jsx';
import Spinner from '../components/Spinner.jsx';

/**
 * PropertiesPage.jsx
 * - Route: '/properties'
 * - Fetches all properties (GET /properties).
 * - Sorts by id descending and displays all.
 * - Manages loading and error states.
 */
function PropertiesPage() {
  const [properties, setProperties] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    fetch("http://localhost:8000/properties")
      .then((res) => {
        if (!res.ok) throw new Error("Fetch error");
        return res.json();
      })
      .then((data) => {
        const sortedDesc = [...data].sort((a, b) => b.id - a.id);
        setProperties(sortedDesc);
        setLoading(false);
      })
      .catch((err) => {
        console.error(err);
        setError(err.message);
        setLoading(false);
      });
  }, []);

  if (loading) {
    return (
      <div className="container mx-auto py-8 px-4 text-center">
        <Spinner color="#dc2626" size={60} loading={true} />
        <p>Loading all listings…</p>
      </div>
    );
  }
  if (error) {
    return (
      <div className="container mx-auto py-8 px-4 text-center">
        <p className="text-red-600">Error: {error}</p>
      </div>
    );
  }

  return (
    <PropertyList title="All Listings">
      {properties.map((property) => (
        <PropertyListItem key={property.id} property={property} />
      ))}
    </PropertyList>
  );
}

export default PropertiesPage;
```
- Displays all property listings.

### 5.3 `src/pages/AddProperty.jsx`
```jsx
import React, { useState } from 'react';
import { useNavigate } from 'react-router-dom';
import Spinner from '../components/Spinner.jsx';

/**
 * AddProperty.jsx
 * - Route: '/add'
 * - Controlled form for adding a new property listing.
 * - Validates required fields and positive price.
 * - Sends POST /properties to the API.
 * - Shows loading, error, and success feedback.
 * - Redirects to '/' after a successful addition.
 */
function AddProperty() {
  const initialForm = { title: "", location: "", price: "", description: "" };
  const [formData, setFormData] = useState(initialForm);
  const [error, setError] = useState("");
  const [success, setSuccess] = useState(false);
  const [loading, setLoading] = useState(false);
  const navigate = useNavigate();

  const handleChange = (e) => {
    setFormData((prev) => ({ ...prev, [e.target.name]: e.target.value }));
  };

  const handleClear = () => {
    setFormData(initialForm);
    setError("");
    setSuccess(false);
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    const { title, location, price, description } = formData;

    if (!title || !location || !price || !description) {
      setError("⚠️ All fields are required.");
      setSuccess(false);
      return;
    }
    const parsedPrice = parseFloat(price);
    if (isNaN(parsedPrice) || parsedPrice <= 0) {
      setError("⚠️ Price must be greater than 0.");
      setSuccess(false);
      return;
    }

    setLoading(true);
    fetch("http://localhost:8000/properties", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ title, location, price: parsedPrice, description }),
    })
      .then((res) => {
        setLoading(false);
        if (!res.ok) throw new Error("Add failed.");
        return res.json();
      })
      .then((newProp) => {
        setError("");
        setSuccess(true);
        setTimeout(() => navigate("/"), 1000);
      })
      .catch((err) => {
        setLoading(false);
        setError(err.message);
        setSuccess(false);
      });
  };

  return (
    <div className="container mx-auto py-8 px-4">
      <div className="bg-white rounded-lg shadow-lg overflow-hidden max-w-lg mx-auto">
        <div className="bg-red-600 p-4">
          <h2 className="text-2xl font-semibold text-white">Add a Property</h2>
        </div>
        <div className="p-6 space-y-4">
          {error && <p className="text-red-600 font-medium">{error}</p>}
          {success && <p className="text-green-600 font-medium">✅ Property added successfully! Redirecting…</p>}
          {loading && <Spinner color="#dc2626" size={50} loading={true} />}
          <form onSubmit={handleSubmit} className="space-y-4">
            <input
              type="text"
              name="title"
              placeholder="Property Title"
              value={formData.title}
              onChange={handleChange}
              className="w-full border-gray-300 border rounded-lg p-3 focus:ring-2 focus:ring-red-400"
            />
            <input
              type="text"
              name="location"
              placeholder="Location (City & Neighborhood)"
              value={formData.location}
              onChange={handleChange}
              className="w-full border-gray-300 border rounded-lg p-3 focus:ring-2 focus:ring-red-400"
            />
            <input
              type="number"
              name="price"
              placeholder="Price (€)"
              value={formData.price}
              onChange={handleChange}
              min="0"
              className="w-full border-gray-300 border rounded-lg p-3 focus:ring-2 focus:ring-red-400"
            />
            <textarea
              name="description"
              placeholder="Detailed Description"
              value={formData.description}
              onChange={handleChange}
              rows={6}
              className="w-full border-gray-300 border rounded-lg p-3 focus:ring-2 focus:ring-red-400"
            ></textarea>
            <div className="flex gap-4">
              <button
                type="submit"
                className="bg-red-600 text-white px-6 py-2 rounded hover:bg-red-700 transition-colors"
              >
                Add
              </button>
              <button
                type="button"
                onClick={handleClear}
                className="bg-gray-300 text-gray-800 px-6 py-2 rounded hover:bg-gray-400 transition-colors"
              >
                Clear
              </button>
            </div>
          </form>
        </div>
      </div>
    </div>
  );
}

export default AddProperty;
```
- Includes number input with `min="0"` to prevent negative.

### 5.4 `src/pages/EditProperty.jsx`
```jsx
import React, { useEffect, useState } from 'react';
import { useParams, useNavigate } from 'react-router-dom';
import Spinner from '../components/Spinner.jsx';

/**
 * EditProperty.jsx
 * - Route: '/edit/:id'
 * - Fetches the property to edit (GET /properties/:id).
 * - Prefills form with existing data.
 * - PUT /properties/:id to save changes.
 * - DELETE /properties/:id to delete.
 * - Redirects to /properties after success.
 */
function EditProperty() {
  const { id } = useParams();
  const navigate = useNavigate();
  const [formData, setFormData] = useState({ title: "", location: "", price: "", description: "" });
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");
  const [success, setSuccess] = useState(false);
  const [deleting, setDeleting] = useState(false);

  useEffect(() => {
    fetch(`http://localhost:8000/properties/${id}`)
      .then((res) => {
        if (res.status === 404) throw new Error("Property not found");
        if (!res.ok) throw new Error("Fetch error");
        return res.json();
      })
      .then((data) => {
        setFormData({
          title: data.title,
          location: data.location,
          price: data.price.toString(),
          description: data.description,
        });
        setLoading(false);
      })
      .catch((err) => {
        console.error(err);
        setError(err.message);
        setLoading(false);
      });
  }, [id]);

  const handleChange = (e) => {
    setFormData((prev) => ({ ...prev, [e.target.name]: e.target.value }));
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    const { title, location, price, description } = formData;

    if (!title || !location || !price || !description) {
      setError("⚠️ All fields are required.");
      setSuccess(false);
      return;
    }
    const parsedPrice = parseFloat(price);
    if (isNaN(parsedPrice) || parsedPrice <= 0) {
      setError("⚠️ Price must be greater than 0.");
      setSuccess(false);
      return;
    }

    setLoading(true);
    fetch(`http://localhost:8000/properties/${id}`, {
      method: "PUT",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ title, location, price: parsedPrice, description }),
    })
      .then((res) => {
        setLoading(false);
        if (!res.ok) throw new Error("Update failed.");
        return res.json();
      })
      .then((updated) => {
        setError("");
        setSuccess(true);
        setTimeout(() => navigate("/properties"), 1000);
      })
      .catch((err) => {
        setLoading(false);
        setError(err.message);
        setSuccess(false);
      });
  };

  const handleDelete = () => {
    if (confirm("Are you sure you want to delete?")) {
      setDeleting(true);
      fetch(`http://localhost:8000/properties/${id}`, { method: "DELETE" })
        .then((res) => {
          setDeleting(false);
          if (!res.ok) throw new Error("Delete failed.");
          navigate("/properties");
        })
        .catch((err) => {
          setError(err.message);
          setDeleting(false);
        });
    }
  };

  if (loading) {
    return (
      <div className="container mx-auto py-8 px-4 text-center">
        <Spinner color="#dc2626" size={60} loading={true} />
        <p>Loading details…</p>
      </div>
    );
  }
  if (error && !deleting) {
    return (
      <div className="container mx-auto py-8 px-4">
        <p className="text-red-600">Error: {error}</p>
      </div>
    );
  }

  return (
    <div className="container mx-auto py-8 px-4">
      <div className="bg-white rounded-lg shadow-lg overflow-hidden max-w-lg mx-auto">
        <div className="bg-red-600 p-4">
          <h2 className="text-2xl font-semibold text-white">Edit Listing</h2>
        </div>
        <div className="p-6 space-y-4">
          {error && <p className="text-red-600 font-medium">{error}</p>}
          {success && <p className="text-green-600 font-medium">✅ Update successful! Redirecting…</p>}
          {deleting && <Spinner color="#dc2626" size={50} loading={true} />}
          <form onSubmit={handleSubmit} className="space-y-4">
            <input
              type="text"
              name="title"
              placeholder="Title"
              value={formData.title}
              onChange={handleChange}
              className="w-full border-gray-300 border rounded-lg p-3 focus:ring-2 focus:ring-red-400"
            />
            <input
              type="text"
              name="location"
              placeholder="Location"
              value={formData.location}
              onChange={handleChange}
              className="w-full border-gray-300 border rounded-lg p-3 focus:ring-2 focus:ring-red-400"
            />
            <input
              type="number"
              name="price"
              placeholder="Price (€)"
              value={formData.price}
              onChange={handleChange}
              min="0"
              className="w-full border-gray-300 border rounded-lg p-3 focus:ring-2 focus:ring-red-400"
            />
            <textarea
              name="description"
              placeholder="Description"
              value={formData.description}
              onChange={handleChange}
              rows={6}
              className="w-full border-gray-300 border rounded-lg p-3 focus:ring-2 focus:ring-red-400"
            ></textarea>
            <div className="flex gap-4">
              <button
                type="submit"
                className="bg-red-600 text-white px-6 py-2 rounded hover:bg-red-700 transition-colors"
              >
                Save
              </button>
              <button
                type="button"
                onClick={handleDelete}
                className="bg-red-600 text-white px-6 py-2 rounded hover:bg-red-700 transition-colors"
              >
                Delete
              </button>
            </div>
          </form>
        </div>
      </div>
    </div>
  );
}

export default EditProperty;
```
- Handles editing and deletion of a listing.

### 5.5 `src/pages/PropertyDetail.jsx`
```jsx
import React, { useEffect, useState } from 'react';
import { useParams, useNavigate } from 'react-router-dom';
import Spinner from '../components/Spinner.jsx';

/**
 * PropertyDetail.jsx
 * - Route: '/property/:id'
 * - Fetches a property detail (GET /properties/:id).
 * - Displays title, location, price, full description.
 * - "Delete" button performs DELETE /properties/:id and redirects to /properties.
 */
function PropertyDetail() {
  const { id } = useParams();
  const navigate = useNavigate();
  const [property, setProperty] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);
  const [deleting, setDeleting] = useState(false);

  useEffect(() => {
    fetch(`http://localhost:8000/properties/${id}`)
      .then((res) => {
        if (res.status === 404) throw new Error("Property not found");
        if (!res.ok) throw new Error("Fetch error");
        return res.json();
      })
      .then((data) => {
        setProperty(data);
        setLoading(false);
      })
      .catch((err) => {
        console.error(err);
        setError(err.message);
        setLoading(false);
      });
  }, [id]);

  const handleDelete = () => {
    if (confirm("Are you sure you want to delete?")) {
      setDeleting(true);
      fetch(`http://localhost:8000/properties/${id}`, { method: "DELETE" })
        .then((res) => {
          setDeleting(false);
          if (!res.ok) throw new Error("Delete failed."); 
          navigate("/properties");
        })
        .catch((err) => {
          console.error(err);
          setError(err.message);
          setDeleting(false);
        });
    }
  };

  if (loading) {
    return (
      <div className="container mx-auto py-8 px-4 text-center">
        <Spinner color="#dc2626" size={60} loading={true} />
        <p>Loading details…</p>
      </div>
    );
  }
  if (error && !deleting) {
    return (
      <div className="container mx-auto py-8 px-4">
        <p className="text-red-600">Error: {error}</p>
      </div>
    );
  }
  if (!property) {
    return (
      <div className="container mx-auto py-8 px-4">
        <p className="text-red-600">Property not found.</p>
      </div>
    );
  }

  return (
    <div className="container mx-auto py-8 px-4">
      <div className="bg-white rounded-lg shadow-lg overflow-hidden">
        <div className="bg-red-600 p-4">
          <h2 className="text-2xl font-semibold text-white">{property.title}</h2>
        </div>
        <div className="p-6 space-y-4">
          <p className="text-gray-700">
            <span className="font-semibold">📍 Location:</span> {property.location}
          </p>
          <p className="text-red-600 font-bold">
            <span className="font-semibold">💰 Price:</span> €
            {Number(property.price).toLocaleString()}
          </p>
          <div>
            <span className="font-semibold">📝 Description:</span>
            <p className="mt-2 text-gray-600">{property.description}</p>
          </div>
        </div>
        <div className="bg-gray-50 p-6 flex justify-end">
          <button
            onClick={handleDelete}
            className="bg-red-600 text-white px-5 py-2 rounded hover:bg-red-700 transition-colors"
            disabled={deleting}
          >
            {deleting ? "Deleting…" : "Delete Listing"}
          </button>
        </div>
      </div>
    </div>
  );
}

export default PropertyDetail;
```
- Displays full details and allows deletion.

---

## 6. Static Pages

### `src/pages/About.jsx`
```jsx
import React from 'react';

/**
 * About.jsx
 * - Route: '/about'
 * - Static page describing the project, author, and course.
 */
function About() {
  return (
    <div className="container mx-auto py-8 px-4">
      <div className="bg-white rounded-lg shadow-lg p-6">
        <h2 className="text-2xl font-semibold mb-4">About</h2>
        <p className="text-gray-700 mb-2">
          This project was built by Koen Bulcke for the C1617 : Frameworks JavaScript course at LLLC (CSL). 
          It demonstrates proficiency in React components, state management, routing, CRUD operations, and responsive design.
        </p>
        <ul className="list-disc ml-6 text-gray-700">
          <li>Functional Components</li>
          <li>React Hooks (useState, useEffect)</li>
          <li>React Router for navigation</li>
          <li>CRUD with JSON-Server</li>
          <li>Responsive UI with Tailwind CSS</li>
          <li>User feedback (loading, errors, success)</li>
        </ul>
      </div>
    </div>
  );
}

export default About;
```

### `src/pages/Contact.jsx`
```jsx
import React from 'react';

/**
 * Contact.jsx
 * - Route: '/contact'
 * - Displays contact details for Koen Bulcke.
 */
function Contact() {
  return (
    <div className="container mx-auto py-8 px-4">
      <div className="bg-white rounded-lg shadow-lg p-6 max-w-md mx-auto">
        <h2 className="text-2xl font-semibold mb-4">Contact</h2>
        <p className="text-gray-700 mb-2"><strong>Name:</strong> Koen Bulcke</p>
        <p className="text-gray-700 mb-2"><strong>Email:</strong> koen.bulcke@gmail.com</p>
        <p className="text-gray-700"><strong>Phone:</strong> +32 472 39 80 90</p>
      </div>
    </div>
  );
}

export default Contact;
```

### `src/pages/NotFoundPage.jsx`
```jsx
import React from 'react';

/**
 * NotFoundPage.jsx
 * - Route: any undefined path
 * - Displays "404 – Page Not Found".
 */
function NotFoundPage() {
  return (
    <div className="container mx-auto py-8 px-4 text-center">
      <h2 className="text-3xl font-bold text-red-600">404 – Page Not Found</h2>
      <p className="text-gray-700 mt-4">
        Sorry, the page you are looking for does not exist.
      </p>
    </div>
  );
}

export default NotFoundPage;
```

---

## 7. State Management & Hooks

- **useState**: manages local state for data, loading, error, success, deleting, isExpanded.
- **useEffect**: fetches data on component mount or when a parameter (`:id`) changes.
- **useParams** (React Router): retrieves `:id` from the URL for EditProperty and PropertyDetail.
- **useNavigate** (React Router): redirects after create, update, or delete operations.

---

## 8. API Integration & CRUD

- **`db.json`** contains a `"properties"` array with objects:
  ```json
  {
    "properties": [
      {
        "id": 1,
        "title": "Spacious family home in Kirchberg",
        "location": "Kirchberg, Luxembourg",
        "price": 1250000,
        "description": "..."
      },
      {
        "id": 2,
        "title": "Charming 2-room apartment in Belair",
        "location": "Belair, Luxembourg",
        "price": 850000,
        "description": "..."
      }
      /* … more listings … */
    ]
  }
  ```
- **JSON-Server Endpoints**:
  - `GET /properties` → returns all listings.
  - `GET /properties/:id` → returns a single listing.
  - `POST /properties` → adds a new listing.
  - `PUT /properties/:id` → updates a listing.
  - `DELETE /properties/:id` → deletes a listing.

- **Fetch Pattern** (example in HomePage):
  ```js
  fetch("http://localhost:8000/properties")
    .then(res => {
      if (!res.ok) throw new Error("Fetch error");
      return res.json();
    })
    .then(data => {
      // handle data
    })
    .catch(err => {
      // handle error
    });
  ```

---

## 9. UI/UX & Tailwind CSS

1. **Responsive Design**:
   - Use `md:` prefixes for mobile-to-desktop adjustments.
   - Grids for cards: `grid gap-6 md:grid-cols-3`.

2. **Color Theme**:
   - Red/white/gray: `bg-red-600`, `text-red-600`, `bg-gray-100`, `bg-white`.

3. **User Feedback**:
   - **Spinner** component for loading states.
   - **Error messages**: red text (`text-red-600`).
   - **Success messages**: green text (`text-green-600`).

4. **Forms**:
   - Controlled `<input>` and `<textarea>` with `value` and `onChange`.
   - `min="0"` on number input to prevent negative values.

---

## 10. Validation & Security

- **Client-side Validation**:
  - Checks for empty fields.
  - Ensures price is a positive number.
  - Displays appropriate error messages.

- **ESLint**:
  - Rules for React, Hooks, and security (plugins: `eslint-plugin-react`, `eslint-plugin-react-hooks`, `eslint-plugin-security`).

- **User Feedback**:
  - “⚠️ All fields are required.”
  - “⚠️ Price must be greater than 0.”
  - Display API or network errors clearly.

---

## 11. Launch & Deployment

1. **Install**  
   ```bash
   npm install
   ```
2. **Run Locally**  
   ```bash
   npm run server    # starts JSON-Server on port 8000
   npm run dev       # starts Vite on port 5173
   # or
   npm start         # runs both in parallel
   ```
3. **Access**  
   Visit http://localhost:5173 to explore the app.

4. **Production Build**  
   ```bash
   npm run build
   ```
   - Vite generates a `dist/` folder ready for deployment.
   - Deploy the `dist/` folder to a static hosting service (Netlify, Vercel, GitHub Pages).

---

## 12. Conclusion

The **Real Estate Finder** project fulfills all the requirements of the **C1617 : Frameworks JavaScript** course:

- **Reusable Functional Components**  
- **Routing** with React Router  
- **State Management** with `useState` and `useEffect`  
- **CRUD Operations** with JSON-Server  
- **Responsive UI** using Tailwind CSS  
- **User Feedback** for loading, errors, and success  
- **Common Layout** with NavBar and Outlet  

This documentation, written by **Koen Bulcke** for a **junior React developer**, explains the **logic, architecture, and data flow** in detail.

*(End of document)*
