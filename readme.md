# Image Loader with URL Hash

This is a simple HTML + JavaScript script that loads and displays an image from **Imgur** using the URL hash (`#`).  

## 🚀 How it Works
1. The script listens for changes in the browser’s URL hash (`window.onhashchange`).
2. When the hash changes, the page reloads automatically.
3. It extracts the image **ID** from the hash (last part of the string).
4. It builds the Imgur URL in the format:
