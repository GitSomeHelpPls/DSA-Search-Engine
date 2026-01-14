# DSA Search Engine

**Author:** Katherine

## Overview

A DSA problem search engine leveraging web scraping, efficient data storage, and a Node.js backend implementing TF-IDF to provide relevant results for user queries via a web interface.

Search through 3500+ coding problems from platforms like Codeforces, CodeChef, and LeetCode.

## Installation

```bash
npm install
```

## Usage

**Development Mode:**
```bash
npm run dev
```

**Production Mode:**
```bash
npm start
```

**Scrape Problems:**
```bash
npm run scrape
```

**Merge Problem Data:**
```bash
npm run merge
```

## Technologies Used

- **Node.js & Express** - Backend server
- **Natural.js** - TF-IDF text processing
- **Puppeteer** - Web scraping
- **HTML/CSS/JavaScript** - Frontend interface

## Features

- Full-text search across multiple coding platforms
- TF-IDF ranking for relevant results
- Fast and efficient search algorithm
- Clean, responsive user interface

## License

ISC
