<html>
<body>
<!--StartFragment--><html><head></head><body><h1>JavaScript Coding Standard</h1>
<blockquote>
<p><strong>Project:</strong> SWEEP — Smart Waste Exchange &amp; Eco Platform
<strong>Stack:</strong> React 18 (Frontend) · Express.js (Backend)
<strong>Linter:</strong> ESLint with Airbnb Config
<strong>Group:</strong> 2 · 51th Batch, CSE, Jahangirnagar University</p>
</blockquote>
<hr>
<h2>Table of Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/8d3fd6ba-f55f-48ec-9f91-c6657b619aec#1-naming-conventions">Naming Conventions</a></li>
<li><a href="https://claude.ai/chat/8d3fd6ba-f55f-48ec-9f91-c6657b619aec#2-layout-conventions">Layout Conventions</a></li>
<li><a href="https://claude.ai/chat/8d3fd6ba-f55f-48ec-9f91-c6657b619aec#3-react-specific-rules">React-Specific Rules</a></li>
<li><a href="https://claude.ai/chat/8d3fd6ba-f55f-48ec-9f91-c6657b619aec#4-express-specific-rules">Express-Specific Rules</a></li>
<li><a href="https://claude.ai/chat/8d3fd6ba-f55f-48ec-9f91-c6657b619aec#5-member-order">Member Order</a></li>
<li><a href="https://claude.ai/chat/8d3fd6ba-f55f-48ec-9f91-c6657b619aec#6-comments">Comments</a></li>
<li><a href="https://claude.ai/chat/8d3fd6ba-f55f-48ec-9f91-c6657b619aec#7-file-and-folder-naming">File and Folder Naming</a></li>
<li><a href="https://claude.ai/chat/8d3fd6ba-f55f-48ec-9f91-c6657b619aec#8-comparison-of-coding-standards">Comparison of Coding Standards</a></li>
<li><a href="https://claude.ai/chat/8d3fd6ba-f55f-48ec-9f91-c6657b619aec#9-why-eslint-with-airbnb-config">Why ESLint with Airbnb Config</a></li>
<li><a href="https://claude.ai/chat/8d3fd6ba-f55f-48ec-9f91-c6657b619aec#10-eslint-integration-steps">ESLint Integration Steps</a></li>
<li><a href="https://claude.ai/chat/8d3fd6ba-f55f-48ec-9f91-c6657b619aec#11-references">References</a></li>
</ol>
<hr>
<h2>1. Naming Conventions</h2>
<h3>1.1 Variables, Functions, Instances &amp; Objects</h3>
<p>Use <strong>lowerCamelCase</strong> for all variables, functions, objects, and instances. Avoid single-letter names; always be descriptive.</p>
<pre><code class="language-js">// ✗ bad
function q() { }
const OBJEcttsssss = {};

// ✓ good
function fetchWasteListing() { }
const activeCollector = {};
</code></pre>
<blockquote>
<p>eslint: <code>id-length</code>, <code>camelcase</code></p>
</blockquote>
<hr>
<h3>1.2 React Component Names</h3>
<p>React component names must use <strong>PascalCase</strong>. The filename must match the component name exactly.</p>
<pre><code class="language-jsx">// ✗ bad
function wasteListing() { return &lt;div /&gt;; }
export default wasteListing;

// ✓ good  —  file: WasteListing.jsx
function WasteListing() { return &lt;div /&gt;; }
export default WasteListing;
</code></pre>
<blockquote>
<p>eslint: <code>react/jsx-pascal-case</code></p>
</blockquote>
<hr>
<h3>1.3 Custom Hook Names</h3>
<p>All custom hooks must be prefixed with <strong>use</strong>. This is enforced by React's rules of hooks.</p>
<pre><code class="language-js">// ✗ bad
function wasteListingData() { ... }

// ✓ good
function useWasteListings() {
  const [listings, setListings] = useState([]);
  return { listings, setListings };
}
</code></pre>
<blockquote>
<p>eslint: <code>react-hooks/rules-of-hooks</code></p>
</blockquote>
<hr>
<h3>1.4 Express Route &amp; Controller Names</h3>
<p>Route handler functions use <strong>lowerCamelCase</strong>. Route and controller files use <strong>kebab-case</strong> with a role suffix.</p>
<pre><code class="language-js">// ✗ bad
router.get('/listings', GetListings);

// ✓ good  —  file: waste-listing.routes.js
const router = express.Router();
router.get('/listings',  getAllListings);
router.post('/listings', createListing);
router.get('/:id',       getListingById);
</code></pre>
<hr>
<h3>1.5 Constants</h3>
<p>Use <strong>CONSTANT_CASE</strong> — all uppercase with underscores — for values that never change. No trailing underscores.</p>
<pre><code class="language-js">// ✓ Good
const MAX_UPLOAD_SIZE_MB = 5;
const API_BASE_URL       = "https://api.sweep.com";

// ✗ Bad
const maxUploadSizeMb = 5;
const API_BASE_URL_   = "https://api.sweep.com";
</code></pre>
<hr>
<h3>1.6 Enums</h3>
<p>Enum names use <strong>UpperCamelCase</strong>. Enum values use <strong>CONSTANT_CASE</strong>.</p>
<pre><code class="language-js">// ✓ Good
const WasteCategory = {
  PLASTIC:  "PLASTIC",
  PAPER:    "PAPER",
  EWASTE:   "EWASTE",
  ORGANIC:  "ORGANIC",
};

const PickupStatus = {
  PENDING:   "PENDING",
  EN_ROUTE:  "EN_ROUTE",
  COMPLETED: "COMPLETED",
};
</code></pre>
<hr>
<h3>1.7 Booleans</h3>
<p>Boolean variable names must start with <strong>is</strong>, <strong>has</strong>, or <strong>should</strong> to remove ambiguity about type and intent.</p>
<pre><code class="language-js">// ✓ Good
const isVerified       = true;
const hasActivePickup  = false;
const shouldNotifyUser = true;

// ✗ Bad
const verified = true;
const pickup   = false;
</code></pre>
<hr>
<h2>2. Layout Conventions</h2>
<h3>2.1 Indentation</h3>
<p>Use <strong>2 spaces</strong> for indentation. Never use hard tabs.</p>
<pre><code class="language-js">// ✗ bad — 4 spaces
function getPickups() {
    return db.query("SELECT * FROM pickups");
}

// ✓ good — 2 spaces
function getPickups() {
  return db.query("SELECT * FROM pickups");
}
</code></pre>
<blockquote>
<p>eslint: <code>indent</code></p>
</blockquote>
<hr>
<h3>2.2 Space Before Leading Brace</h3>
<p>Always place <strong>1 space</strong> before the opening curly brace.</p>
<pre><code class="language-js">// ✓ good
function createListing(data) {
  validate(data);
}

// ✗ bad
function createListing(data){
  validate(data);
}
</code></pre>
<blockquote>
<p>eslint: <code>space-before-blocks</code></p>
</blockquote>
<hr>
<h3>2.3 Spaces in Conditional Statements</h3>
<p>Place <strong>1 space</strong> before the opening parenthesis in control statements. No space between function name and argument list.</p>
<pre><code class="language-js">// ✓ good
if (isVerified) { approvePickup(); }
while (queue.length &gt; 0) { processNext(); }

// ✗ bad
if(isVerified) { approvePickup (); }
</code></pre>
<blockquote>
<p>eslint: <code>keyword-spacing</code></p>
</blockquote>
<hr>
<h3>2.4 Operator &amp; Comma Spacing</h3>
<p>Always add spaces <strong>around operators</strong> and <strong>after commas</strong>.</p>
<pre><code class="language-js">// ✓ Good
const payout     = weight * pricePerKg * (1 - commission);
const categories = ['PLASTIC', 'PAPER', 'METAL'];

// ✗ Bad
const payout=weight*pricePerKg*(1-commission);
const categories=['PLASTIC','PAPER','METAL'];
</code></pre>
<blockquote>
<p>eslint: <code>space-infix-ops</code>, <code>comma-spacing</code></p>
</blockquote>
<hr>
<h3>2.5 Curly Brackets</h3>
<p>Always use <strong>curly braces</strong> for functions, if-else statements, and loops — even for a single statement.</p>
<pre><code class="language-js">// ✓ Good
if (isCollector) {
  assignPickup(collectorId);
}

// ✗ Bad
if (isCollector)
  assignPickup(collectorId);
</code></pre>
<blockquote>
<p>eslint: <code>curly</code>, <code>brace-style</code></p>
</blockquote>
<hr>
<h3>2.6 Blank Lines</h3>
<p>Do <strong>not</strong> use multiple blank lines to pad code. Separate logical blocks with <strong>at most 1 blank line</strong>.</p>
<pre><code class="language-js">// ✗ bad
const user = await findUser(id);


const listings = await getListings(user.id);

// ✓ good
const user = await findUser(id);

const listings = await getListings(user.id);
</code></pre>
<blockquote>
<p>eslint: <code>no-multiple-empty-lines</code></p>
</blockquote>
<hr>
<h2>3. React-Specific Rules</h2>
<h3>3.1 Functional Components Only</h3>
<p>Use <strong>functional components</strong> with hooks. Class components are not permitted in this project.</p>
<pre><code class="language-jsx">// ✗ bad — class component
class WasteListing extends React.Component {
  render() { return &lt;div&gt;{this.props.title}&lt;/div&gt;; }
}

// ✓ good — functional component
function WasteListing({ title }) {
  return &lt;div&gt;{title}&lt;/div&gt;;
}
</code></pre>
<blockquote>
<p>eslint: <code>react/prefer-stateless-function</code></p>
</blockquote>
<hr>
<h3>3.2 Props Destructuring</h3>
<p>Always <strong>destructure props</strong> in the function signature. Never access <code>props.x</code> inside the body.</p>
<pre><code class="language-jsx">// ✗ bad
function ListingCard(props) {
  return &lt;h2&gt;{props.title}&lt;/h2&gt;;
}

// ✓ good
function ListingCard({ title, weight, category }) {
  return (
    &lt;div className="listing-card"&gt;
      &lt;h2&gt;{title}&lt;/h2&gt;
      &lt;p&gt;{weight}kg — {category}&lt;/p&gt;
    &lt;/div&gt;
  );
}
</code></pre>
<blockquote>
<p>eslint: <code>react/destructuring-assignment</code></p>
</blockquote>
<hr>
<h3>3.3 PropTypes</h3>
<p>Define <strong>PropTypes</strong> for every component to document expected props and enable runtime validation.</p>
<pre><code class="language-jsx">import PropTypes from 'prop-types';

function ListingCard({ title, weight, isActive }) {
  return &lt;div&gt;{title}&lt;/div&gt;;
}

ListingCard.propTypes = {
  title:    PropTypes.string.isRequired,
  weight:   PropTypes.number.isRequired,
  isActive: PropTypes.bool,
};

ListingCard.defaultProps = { isActive: false };
</code></pre>
<blockquote>
<p>eslint: <code>react/prop-types</code></p>
</blockquote>
<hr>
<h3>3.4 Rules of Hooks</h3>
<p>Hooks must only be called at the <strong>top level</strong> of a component or custom hook — never inside loops, conditions, or nested functions.</p>
<pre><code class="language-jsx">// ✗ bad — hook inside condition
function WasteForm({ isLoggedIn }) {
  if (isLoggedIn) {
    const [cat, setCat] = useState('PLASTIC');
  }
}

// ✓ good — hook at top level
function WasteForm({ isLoggedIn }) {
  const [cat, setCat] = useState('PLASTIC');
  if (!isLoggedIn) return &lt;Redirect to="/login" /&gt;;
}
</code></pre>
<blockquote>
<p>eslint: <code>react-hooks/rules-of-hooks</code>, <code>react-hooks/exhaustive-deps</code></p>
</blockquote>
<hr>
<h3>3.5 JSX Formatting</h3>
<p>Multi-line JSX must be wrapped in parentheses. Tags with no children must be self-closed.</p>
<pre><code class="language-jsx">// ✓ Good
return (
  &lt;div className="pickup-card"&gt;
    &lt;WasteImage src={imageUrl} alt="waste" /&gt;
    &lt;h3&gt;{title}&lt;/h3&gt;
    &lt;StatusBadge status={status} /&gt;
  &lt;/div&gt;
);

// ✗ Bad — no parentheses, no self-close
return &lt;div&gt;&lt;WasteImage src={imageUrl}&gt;&lt;/WasteImage&gt;&lt;/div&gt;
</code></pre>
<blockquote>
<p>eslint: <code>react/self-closing-comp</code>, <code>jsx-quotes</code></p>
</blockquote>
<hr>
<h2>4. Express-Specific Rules</h2>
<h3>4.1 Route File Structure</h3>
<p>Routes must be defined in separate files under <code>/routes/</code>. Each file handles one resource. Route handlers must be thin — delegate all logic to a controller.</p>
<pre><code class="language-js">// ✓ good — waste-listing.routes.js
const router = express.Router();
const { getAllListings, createListing,
        updateListing, deleteListing }
  = require('../controllers/waste-listing.controller');

router.get('/',     getAllListings);
router.post('/',    createListing);
router.patch('/:id', updateListing);
router.delete('/:id', deleteListing);

module.exports = router;
</code></pre>
<hr>
<h3>4.2 Controller Structure</h3>
<p>Each controller function must use <strong>async/await</strong>, be wrapped in <strong>try/catch</strong>, and return a consistent JSON response.</p>
<pre><code class="language-js">// ✓ good — waste-listing.controller.js
const getAllListings = async (req, res) =&gt; {
  try {
    const listings = await WasteListingService.getAll();
    res.status(200).json({ success: true, data: listings });
  } catch (error) {
    res.status(500).json({ success: false, message: error.message });
  }
};

module.exports = { getAllListings };
</code></pre>
<hr>
<h3>4.3 Middleware</h3>
<p>Middleware files go in <code>/middleware/</code>. Every middleware function must call <strong>next()</strong> or send a response — never both.</p>
<pre><code class="language-js">// ✓ good — auth.middleware.js
const authenticate = async (req, res, next) =&gt; {
  try {
    const token = req.headers.authorization?.split(' ')[1];
    if (!token) {
      return res.status(401).json({ message: "Unauthorized" });
    }
    req.user = await verifyToken(token);
    next();
  } catch (err) { next(err); }
};
</code></pre>
<hr>
<h3>4.4 Centralised Error Handling</h3>
<p>A single error-handling middleware must be registered <strong>last</strong> in <code>app.js</code>. All errors propagate via <strong>next(error)</strong>.</p>
<pre><code class="language-js">// ✓ good — error.middleware.js
const errorHandler = (err, req, res, next) =&gt; {
  const status  = err.status  || 500;
  const message = err.message || "Internal server error";
  res.status(status).json({ success: false, message });
};

// app.js — register LAST
app.use(errorHandler);
</code></pre>
<hr>
<h3>4.5 Environment Variables</h3>
<p>All environment variables must be read through a single <code>config/config.js</code> file. Never read <code>process.env</code> directly inside routes or controllers.</p>
<pre><code class="language-js">// ✓ good — config/config.js
require('dotenv').config();

module.exports = {
  port:      process.env.PORT       || 5000,
  mongoUri:  process.env.MONGO_URI,
  jwtSecret: process.env.JWT_SECRET,
  nodeEnv:   process.env.NODE_ENV   || "development",
};
</code></pre>
<hr>
<h2>5. Member Order</h2>
<p>Class members <strong>must follow a fixed order</strong> to improve readability and navigation.</p>

Order | Member Type
-- | --
1 | Static properties
2 | Instance properties
3 | Constructor
4 | Static methods
5 | Public methods
6 | Private methods (prefixed with _)


<hr>
<h2>9. Why ESLint with Airbnb Config</h2>
<p>Sweep has a <strong>React 18 frontend</strong> and an <strong>Express REST API backend</strong>. ESLint with the Airbnb config covers both layers through a single configuration file, making it the right fit for this stack.</p>
<p><strong>1. Covers React &amp; Express in One Config</strong>
The Airbnb config includes rules for JSX, React hooks, import order, and modern ES6+, covering both the React frontend and Express backend in a single <code>.eslintrc</code> file.</p>
<p><strong>2. React-Specific Plugin Support</strong>
<code>eslint-plugin-react</code> enforces JSX formatting, component naming, and PropTypes. <code>eslint-plugin-react-hooks</code> enforces the rules of hooks, preventing subtle bugs in functional components.</p>
<p><strong>3. Automatic Error Detection</strong>
Catches violations before they reach production — including missing PropTypes, async routes without try/catch, and undefined variables in useEffect dependency arrays.</p>
<p><strong>4. Automatic Code Formatting</strong>
<code>eslint --fix</code> corrects indentation, spacing, comma style, and brace placement automatically across both React and Express layers.</p>
<p><strong>5. Scalable Plugin Ecosystem</strong>
<code>eslint-plugin-jsdoc</code> enforces JSDoc on all public functions. <code>eslint-plugin-sort-class-members</code> enforces member order. <code>eslint-plugin-check-file</code> enforces file naming conventions per layer.</p>
<hr>
<h2>10. ESLint Integration Steps</h2>
<h3>Step 1 — Install ESLint and Plugins</h3>
<pre><code class="language-bash">npm install --save-dev eslint \
  eslint-config-airbnb \
  eslint-plugin-react \
  eslint-plugin-react-hooks \
  eslint-plugin-import \
  eslint-plugin-jsx-a11y \
  eslint-plugin-jsdoc \
  eslint-plugin-sort-class-members \
  eslint-plugin-check-file
</code></pre>
<h3>Step 2 — Create Configuration File (<code>.eslintrc.json</code>)</h3>
<pre><code class="language-json">{
  "extends": ["airbnb"],
  "plugins": ["react", "react-hooks", "jsdoc", "sort-class-members", "check-file"],
  "env": { "browser": true, "es2021": true, "node": true },
  "rules": {
    "camelcase": "error",
    "indent": ["error", 2],
    "curly": ["error", "all"],
    "no-multiple-empty-lines": ["error", { "max": 1 }],
    "keyword-spacing": ["error", { "before": true, "after": true }],
    "space-before-blocks": "error",
    "react/jsx-pascal-case": "error",
    "react/prop-types": "error",
    "react/destructuring-assignment": ["error", "always"],
    "react-hooks/rules-of-hooks": "error",
    "react-hooks/exhaustive-deps": "warn",
    "jsdoc/require-jsdoc": "error",
    "sort-class-members/sort-class-members": "error",
    "check-file/filename-naming-convention": [
      "error",
      {
        "**/components/**/*.jsx": "PASCAL_CASE",
        "**/hooks/**/*.js": "CAMEL_CASE",
        "**/*.routes.js": "KEBAB_CASE",
        "**/*.controller.js": "KEBAB_CASE"
      }
    ]
  }
}
</code></pre>
<h3>Step 3 — Add Scripts to <code>package.json</code></h3>
<pre><code class="language-json">"scripts": {
  "lint":     "eslint . --ext .js,.jsx",
  "lint:fix": "eslint . --ext .js,.jsx --fix"
}
</code></pre>
<h3>Step 4 — Run ESLint</h3>
<pre><code class="language-bash">npm run lint
</code></pre>
<p>Example output:</p>
<pre><code>WasteListing.jsx
  12:5  error  Component must have propTypes     react/prop-types
  24:1  error  Missing JSDoc comment             jsdoc/require-jsdoc

waste-listing.controller.js
   8:3  error  Missing try/catch in async route
</code></pre>
<h3>Step 5 — Auto-fix Problems</h3>
<pre><code class="language-bash">npm run lint:fix
</code></pre>
<p>ESLint automatically fixes indentation, spacing, commas, brace style, and quote style. Issues like missing JSDoc comments or incorrect filenames must still be fixed manually.</p>
<h3>Step 6 — Install VS Code Extension</h3>
<p>Open <strong>Extensions</strong> (<code>Ctrl+Shift+X</code>), search <strong>ESLint</strong>, and install the extension published by Microsoft. VS Code will underline errors in real time and can auto-fix issues on save.</p>
<hr>
<h2>11. References</h2>
<ol>
<li>https://github.com/airbnb/javascript</li>
<li>https://react.dev/reference/react</li>
<li>https://expressjs.com/en/guide/routing.html</li>
<li>https://eslint.org/docs/rules/</li>
<li>https://github.com/jsx-eslint/eslint-plugin-react</li>
<li>https://www.npmjs.com/package/eslint-plugin-react-hooks</li>
<li>https://jsdoc.app/</li>
<li>https://google.github.io/styleguide/jsguide.html</li>
</ol></body></html><!--EndFragment-->
</body>
</html># JavaScript Coding Standard

> **Project:** SWEEP — Smart Waste Exchange & Eco Platform
> **Stack:** React 18 (Frontend) · Express.js (Backend)
> **Linter:** ESLint with Airbnb Config
> **Group:** 2 · 51th Batch, CSE, Jahangirnagar University

---

## Table of Contents

1. [[Naming Conventions](https://claude.ai/chat/8d3fd6ba-f55f-48ec-9f91-c6657b619aec#1-naming-conventions)](#1-naming-conventions)
2. [[Layout Conventions](https://claude.ai/chat/8d3fd6ba-f55f-48ec-9f91-c6657b619aec#2-layout-conventions)](#2-layout-conventions)
3. [[React-Specific Rules](https://claude.ai/chat/8d3fd6ba-f55f-48ec-9f91-c6657b619aec#3-react-specific-rules)](#3-react-specific-rules)
4. [[Express-Specific Rules](https://claude.ai/chat/8d3fd6ba-f55f-48ec-9f91-c6657b619aec#4-express-specific-rules)](#4-express-specific-rules)
5. [[Member Order](https://claude.ai/chat/8d3fd6ba-f55f-48ec-9f91-c6657b619aec#5-member-order)](#5-member-order)
6. [[Comments](https://claude.ai/chat/8d3fd6ba-f55f-48ec-9f91-c6657b619aec#6-comments)](#6-comments)
7. [[File and Folder Naming](https://claude.ai/chat/8d3fd6ba-f55f-48ec-9f91-c6657b619aec#7-file-and-folder-naming)](#7-file-and-folder-naming)
8. [[Comparison of Coding Standards](https://claude.ai/chat/8d3fd6ba-f55f-48ec-9f91-c6657b619aec#8-comparison-of-coding-standards)](#8-comparison-of-coding-standards)
9. [[Why ESLint with Airbnb Config](https://claude.ai/chat/8d3fd6ba-f55f-48ec-9f91-c6657b619aec#9-why-eslint-with-airbnb-config)](#9-why-eslint-with-airbnb-config)
10. [[ESLint Integration Steps](https://claude.ai/chat/8d3fd6ba-f55f-48ec-9f91-c6657b619aec#10-eslint-integration-steps)](#10-eslint-integration-steps)
11. [[References](https://claude.ai/chat/8d3fd6ba-f55f-48ec-9f91-c6657b619aec#11-references)](#11-references)

---

## 1. Naming Conventions

### 1.1 Variables, Functions, Instances & Objects

Use **lowerCamelCase** for all variables, functions, objects, and instances. Avoid single-letter names; always be descriptive.

```js
// ✗ bad
function q() { }
const OBJEcttsssss = {};

// ✓ good
function fetchWasteListing() { }
const activeCollector = {};
```

> eslint: `id-length`, `camelcase`

---

### 1.2 React Component Names

React component names must use **PascalCase**. The filename must match the component name exactly.

```jsx
// ✗ bad
function wasteListing() { return <div />; }
export default wasteListing;

// ✓ good  —  file: WasteListing.jsx
function WasteListing() { return <div />; }
export default WasteListing;
```

> eslint: `react/jsx-pascal-case`

---

### 1.3 Custom Hook Names

All custom hooks must be prefixed with **use**. This is enforced by React's rules of hooks.

```js
// ✗ bad
function wasteListingData() { ... }

// ✓ good
function useWasteListings() {
  const [listings, setListings] = useState([]);
  return { listings, setListings };
}
```

> eslint: `react-hooks/rules-of-hooks`

---

### 1.4 Express Route & Controller Names

Route handler functions use **lowerCamelCase**. Route and controller files use **kebab-case** with a role suffix.

```js
// ✗ bad
router.get('/listings', GetListings);

// ✓ good  —  file: waste-listing.routes.js
const router = express.Router();
router.get('/listings',  getAllListings);
router.post('/listings', createListing);
router.get('/:id',       getListingById);
```

---

### 1.5 Constants

Use **CONSTANT_CASE** — all uppercase with underscores — for values that never change. No trailing underscores.

```js
// ✓ Good
const MAX_UPLOAD_SIZE_MB = 5;
const API_BASE_URL       = "https://api.sweep.com";

// ✗ Bad
const maxUploadSizeMb = 5;
const API_BASE_URL_   = "https://api.sweep.com";
```

---

### 1.6 Enums

Enum names use **UpperCamelCase**. Enum values use **CONSTANT_CASE**.

```js
// ✓ Good
const WasteCategory = {
  PLASTIC:  "PLASTIC",
  PAPER:    "PAPER",
  EWASTE:   "EWASTE",
  ORGANIC:  "ORGANIC",
};

const PickupStatus = {
  PENDING:   "PENDING",
  EN_ROUTE:  "EN_ROUTE",
  COMPLETED: "COMPLETED",
};
```

---

### 1.7 Booleans

Boolean variable names must start with **is**, **has**, or **should** to remove ambiguity about type and intent.

```js
// ✓ Good
const isVerified       = true;
const hasActivePickup  = false;
const shouldNotifyUser = true;

// ✗ Bad
const verified = true;
const pickup   = false;
```

---

## 2. Layout Conventions

### 2.1 Indentation

Use **2 spaces** for indentation. Never use hard tabs.

```js
// ✗ bad — 4 spaces
function getPickups() {
    return db.query("SELECT * FROM pickups");
}

// ✓ good — 2 spaces
function getPickups() {
  return db.query("SELECT * FROM pickups");
}
```

> eslint: `indent`

---

### 2.2 Space Before Leading Brace

Always place **1 space** before the opening curly brace.

```js
// ✓ good
function createListing(data) {
  validate(data);
}

// ✗ bad
function createListing(data){
  validate(data);
}
```

> eslint: `space-before-blocks`

---

### 2.3 Spaces in Conditional Statements

Place **1 space** before the opening parenthesis in control statements. No space between function name and argument list.

```js
// ✓ good
if (isVerified) { approvePickup(); }
while (queue.length > 0) { processNext(); }

// ✗ bad
if(isVerified) { approvePickup (); }
```

> eslint: `keyword-spacing`

---

### 2.4 Operator & Comma Spacing

Always add spaces **around operators** and **after commas**.

```js
// ✓ Good
const payout     = weight * pricePerKg * (1 - commission);
const categories = ['PLASTIC', 'PAPER', 'METAL'];

// ✗ Bad
const payout=weight*pricePerKg*(1-commission);
const categories=['PLASTIC','PAPER','METAL'];
```

> eslint: `space-infix-ops`, `comma-spacing`

---

### 2.5 Curly Brackets

Always use **curly braces** for functions, if-else statements, and loops — even for a single statement.

```js
// ✓ Good
if (isCollector) {
  assignPickup(collectorId);
}

// ✗ Bad
if (isCollector)
  assignPickup(collectorId);
```

> eslint: `curly`, `brace-style`

---

### 2.6 Blank Lines

Do **not** use multiple blank lines to pad code. Separate logical blocks with **at most 1 blank line**.

```js
// ✗ bad
const user = await findUser(id);


const listings = await getListings(user.id);

// ✓ good
const user = await findUser(id);

const listings = await getListings(user.id);
```

> eslint: `no-multiple-empty-lines`

---

## 3. React-Specific Rules

### 3.1 Functional Components Only

Use **functional components** with hooks. Class components are not permitted in this project.

```jsx
// ✗ bad — class component
class WasteListing extends React.Component {
  render() { return <div>{this.props.title}</div>; }
}

// ✓ good — functional component
function WasteListing({ title }) {
  return <div>{title}</div>;
}
```

> eslint: `react/prefer-stateless-function`

---

### 3.2 Props Destructuring

Always **destructure props** in the function signature. Never access `props.x` inside the body.

```jsx
// ✗ bad
function ListingCard(props) {
  return <h2>{props.title}</h2>;
}

// ✓ good
function ListingCard({ title, weight, category }) {
  return (
    <div className="listing-card">
      <h2>{title}</h2>
      <p>{weight}kg — {category}</p>
    </div>
  );
}
```

> eslint: `react/destructuring-assignment`

---

### 3.3 PropTypes

Define **PropTypes** for every component to document expected props and enable runtime validation.

```jsx
import PropTypes from 'prop-types';

function ListingCard({ title, weight, isActive }) {
  return <div>{title}</div>;
}

ListingCard.propTypes = {
  title:    PropTypes.string.isRequired,
  weight:   PropTypes.number.isRequired,
  isActive: PropTypes.bool,
};

ListingCard.defaultProps = { isActive: false };
```

> eslint: `react/prop-types`

---

### 3.4 Rules of Hooks

Hooks must only be called at the **top level** of a component or custom hook — never inside loops, conditions, or nested functions.

```jsx
// ✗ bad — hook inside condition
function WasteForm({ isLoggedIn }) {
  if (isLoggedIn) {
    const [cat, setCat] = useState('PLASTIC');
  }
}

// ✓ good — hook at top level
function WasteForm({ isLoggedIn }) {
  const [cat, setCat] = useState('PLASTIC');
  if (!isLoggedIn) return <Redirect to="/login" />;
}
```

> eslint: `react-hooks/rules-of-hooks`, `react-hooks/exhaustive-deps`

---

### 3.5 JSX Formatting

Multi-line JSX must be wrapped in parentheses. Tags with no children must be self-closed.

```jsx
// ✓ Good
return (
  <div className="pickup-card">
    <WasteImage src={imageUrl} alt="waste" />
    <h3>{title}</h3>
    <StatusBadge status={status} />
  </div>
);

// ✗ Bad — no parentheses, no self-close
return <div><WasteImage src={imageUrl}></WasteImage></div>
```

> eslint: `react/self-closing-comp`, `jsx-quotes`

---

## 4. Express-Specific Rules

### 4.1 Route File Structure

Routes must be defined in separate files under `/routes/`. Each file handles one resource. Route handlers must be thin — delegate all logic to a controller.

```js
// ✓ good — waste-listing.routes.js
const router = express.Router();
const { getAllListings, createListing,
        updateListing, deleteListing }
  = require('../controllers/waste-listing.controller');

router.get('/',     getAllListings);
router.post('/',    createListing);
router.patch('/:id', updateListing);
router.delete('/:id', deleteListing);

module.exports = router;
```

---

### 4.2 Controller Structure

Each controller function must use **async/await**, be wrapped in **try/catch**, and return a consistent JSON response.

```js
// ✓ good — waste-listing.controller.js
const getAllListings = async (req, res) => {
  try {
    const listings = await WasteListingService.getAll();
    res.status(200).json({ success: true, data: listings });
  } catch (error) {
    res.status(500).json({ success: false, message: error.message });
  }
};

module.exports = { getAllListings };
```

---

### 4.3 Middleware

Middleware files go in `/middleware/`. Every middleware function must call **next()** or send a response — never both.

```js
// ✓ good — auth.middleware.js
const authenticate = async (req, res, next) => {
  try {
    const token = req.headers.authorization?.split(' ')[1];
    if (!token) {
      return res.status(401).json({ message: "Unauthorized" });
    }
    req.user = await verifyToken(token);
    next();
  } catch (err) { next(err); }
};
```

---

### 4.4 Centralised Error Handling

A single error-handling middleware must be registered **last** in `app.js`. All errors propagate via **next(error)**.

```js
// ✓ good — error.middleware.js
const errorHandler = (err, req, res, next) => {
  const status  = err.status  || 500;
  const message = err.message || "Internal server error";
  res.status(status).json({ success: false, message });
};

// app.js — register LAST
app.use(errorHandler);
```

---

### 4.5 Environment Variables

All environment variables must be read through a single `config/config.js` file. Never read `process.env` directly inside routes or controllers.

```js
// ✓ good — config/config.js
require('dotenv').config();

module.exports = {
  port:      process.env.PORT       || 5000,
  mongoUri:  process.env.MONGO_URI,
  jwtSecret: process.env.JWT_SECRET,
  nodeEnv:   process.env.NODE_ENV   || "development",
};
```

---

## 5. Member Order

Class members **must follow a fixed order** to improve readability and navigation.

| Order | Member Type |
| ----- | ----------- |
| 1 | Static properties |
| 2 | Instance properties |
| 3 | Constructor |
| 4 | Static methods |
| 5 | Public methods |
| 6 | Private methods (prefixed with `_`) |

```js
// ✓ Good Practice
class WasteListingService {
  static MAX_WEIGHT_KG = 1000;           // 1. Static property

  listingId;                             // 2. Instance property

  constructor(listingId) {               // 3. Constructor
    this.listingId = listingId;
  }

  static getMaxWeight() { ... }         // 4. Static method

  async publish() { ... }               // 5. Public method

  async _save() { ... }                 // 6. Private method
}
```

> eslint: `sort-class-members/sort-class-members`

---

## 6. Comments

### 6.1 Single Line Comments

Use `//` on a **new line above** the subject. Put an empty line before the comment unless it is the first line of a block.

```js
// ✗ bad
const isActive = true;  // is listing active

// ✓ good
// is listing active
const isActive = true;
```

> eslint: `spaced-comment`

---

### 6.2 Multi-line Comments

Use `/** ... */` for multi-line comments.

```js
// ✓ good
/**
 * Aggregates pickup lots for a collector
 * and lists them on the marketplace.
 */
function aggregatePickups(collectorId) { ... }
```

---

### 6.3 JSDoc Comments

All **public functions, classes, and Express route controllers** must include JSDoc comments.

```js
/**
 * Calculates collector payout after platform commission.
 *
 * @param {number} weight         - Collected weight in kg.
 * @param {number} pricePerKg     - Agreed price per kg.
 * @param {number} commissionRate - Platform commission rate (0–1).
 * @returns {number} Net payout amount.
 */
function calculatePayout(weight, pricePerKg, commissionRate) {
  return weight * pricePerKg * (1 - commissionRate);
}

/**
 * @route  GET /api/listings
 * @desc   Get all available waste listings
 * @access Private
 */
const getAllListings = async (req, res) => { ... };
```

> eslint: `eslint-plugin-jsdoc`

---

## 7. File and Folder Naming

Consistent naming makes the codebase easy to navigate across both the React and Express layers.

### React (Frontend)

| Type | Convention | Example |
| ---- | ---------- | ------- |
| Components | PascalCase | `WasteListing.jsx` |
| Hooks | camelCase | `useWasteListings.js` |
| Services / Utils | kebab-case | `waste-api.js` |
| Test files | Mirror + `.test` | `WasteListing.test.jsx` |

### Express (Backend)

| Type | Convention | Example |
| ---- | ---------- | ------- |
| Routes | kebab-case + `.routes.js` | `waste-listing.routes.js` |
| Controllers | kebab-case + `.controller.js` | `waste-listing.controller.js` |
| Services | kebab-case + `.service.js` | `waste-listing.service.js` |
| Middleware | kebab-case + `.middleware.js` | `auth.middleware.js` |

### Project Structure

```
sweep/
├── client/                     # React frontend
│   └── src/
│       ├── components/
│       │   ├── WasteListing.jsx
│       │   └── CollectorCard.jsx
│       ├── hooks/
│       │   └── useWasteListings.js
│       └── services/
│           └── waste-api.js
└── server/                     # Express backend
    ├── controllers/
    │   └── waste-listing.controller.js
    ├── routes/
    │   └── waste-listing.routes.js
    ├── services/
    │   └── waste-listing.service.js
    └── middleware/
        └── auth.middleware.js
```

---

## 8. Comparison of Coding Standards

| Standard | Description | Strengths | Limitations |
| -------- | ----------- | --------- | ----------- |
| **Google JS Style Guide** | Comprehensive guide for large-scale JavaScript applications | Well-documented; covers naming, formatting & structure; enterprise-ready | Guidelines only; not auto-enforced; needs extra ESLint config |
| **Airbnb JS Style Guide** | Popular community guide based on ES6+ best practices | Excellent JSX/React support; easy ESLint integration; large community | Many rules; can be strict for small projects |
| **StandardJS** | Zero-config minimalistic standard | No setup needed; easy to adopt; good for rapid development | Cannot customise rules; lacks React specifics |
| **ESLint** ✓ | Highly configurable linter with a plugin ecosystem | Fully customisable; React + Express plugins; auto-fix; real-time IDE feedback | Initial config takes some effort |

---

## 9. Why ESLint with Airbnb Config

Sweep has a **React 18 frontend** and an **Express REST API backend**. ESLint with the Airbnb config covers both layers through a single configuration file, making it the right fit for this stack.

**1. Covers React & Express in One Config**
The Airbnb config includes rules for JSX, React hooks, import order, and modern ES6+, covering both the React frontend and Express backend in a single `.eslintrc` file.

**2. React-Specific Plugin Support**
`eslint-plugin-react` enforces JSX formatting, component naming, and PropTypes. `eslint-plugin-react-hooks` enforces the rules of hooks, preventing subtle bugs in functional components.

**3. Automatic Error Detection**
Catches violations before they reach production — including missing PropTypes, async routes without try/catch, and undefined variables in useEffect dependency arrays.

**4. Automatic Code Formatting**
`eslint --fix` corrects indentation, spacing, comma style, and brace placement automatically across both React and Express layers.

**5. Scalable Plugin Ecosystem**
`eslint-plugin-jsdoc` enforces JSDoc on all public functions. `eslint-plugin-sort-class-members` enforces member order. `eslint-plugin-check-file` enforces file naming conventions per layer.

---

## 10. ESLint Integration Steps

### Step 1 — Install ESLint and Plugins

```bash
npm install --save-dev eslint \
  eslint-config-airbnb \
  eslint-plugin-react \
  eslint-plugin-react-hooks \
  eslint-plugin-import \
  eslint-plugin-jsx-a11y \
  eslint-plugin-jsdoc \
  eslint-plugin-sort-class-members \
  eslint-plugin-check-file
```

### Step 2 — Create Configuration File (`.eslintrc.json`)

```json
{
  "extends": ["airbnb"],
  "plugins": ["react", "react-hooks", "jsdoc", "sort-class-members", "check-file"],
  "env": { "browser": true, "es2021": true, "node": true },
  "rules": {
    "camelcase": "error",
    "indent": ["error", 2],
    "curly": ["error", "all"],
    "no-multiple-empty-lines": ["error", { "max": 1 }],
    "keyword-spacing": ["error", { "before": true, "after": true }],
    "space-before-blocks": "error",
    "react/jsx-pascal-case": "error",
    "react/prop-types": "error",
    "react/destructuring-assignment": ["error", "always"],
    "react-hooks/rules-of-hooks": "error",
    "react-hooks/exhaustive-deps": "warn",
    "jsdoc/require-jsdoc": "error",
    "sort-class-members/sort-class-members": "error",
    "check-file/filename-naming-convention": [
      "error",
      {
        "**/components/**/*.jsx": "PASCAL_CASE",
        "**/hooks/**/*.js": "CAMEL_CASE",
        "**/*.routes.js": "KEBAB_CASE",
        "**/*.controller.js": "KEBAB_CASE"
      }
    ]
  }
}
```

### Step 3 — Add Scripts to `package.json`

```json
"scripts": {
  "lint":     "eslint . --ext .js,.jsx",
  "lint:fix": "eslint . --ext .js,.jsx --fix"
}
```

### Step 4 — Run ESLint

```bash
npm run lint
```

Example output:

```
WasteListing.jsx
  12:5  error  Component must have propTypes     react/prop-types
  24:1  error  Missing JSDoc comment             jsdoc/require-jsdoc

waste-listing.controller.js
   8:3  error  Missing try/catch in async route
```

### Step 5 — Auto-fix Problems

```bash
npm run lint:fix
```

ESLint automatically fixes indentation, spacing, commas, brace style, and quote style. Issues like missing JSDoc comments or incorrect filenames must still be fixed manually.

### Step 6 — Install VS Code Extension

Open **Extensions** (`Ctrl+Shift+X`), search **ESLint**, and install the extension published by Microsoft. VS Code will underline errors in real time and can auto-fix issues on save.

---

## 11. References

1. https://github.com/airbnb/javascript
2. https://react.dev/reference/react
3. https://expressjs.com/en/guide/routing.html
4. https://eslint.org/docs/rules/
5. https://github.com/jsx-eslint/eslint-plugin-react
6. https://www.npmjs.com/package/eslint-plugin-react-hooks
7. https://jsdoc.app/
8. https://google.github.io/styleguide/jsguide.html