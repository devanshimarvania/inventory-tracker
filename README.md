# Inventory Tracker

A real-time inventory management web application built with React.js, Redux Toolkit, and Firebase Realtime Database.

## Tech Stack

- React.js + Vite
- Redux Toolkit + Redux Thunk
- Firebase Realtime Database
- Custom CSS (no UI library)

## Features

- Add new products with name, category, stock quantity and price
- View all products in a clean data table
- Edit product details with instant sync
- Delete products with confirmation alert
- Low stock alert for products below 10 units
- Search products by name or category
- Sort products by name, stock or price
- Real-time sync with Firebase

## Project Structure
```
inventory-tracker/
├── index.html
├── vite.config.js
├── src/
│   ├── app/
│   │   └── store.js
│   ├── features/
│   │   └── inventory/
│   │       ├── inventorySlice.js
│   │       └── inventoryThunks.js
│   ├── firebase/
│   │   └── firebaseConfig.js
│   ├── components/
│   │   ├── ProductTable.jsx
│   │   ├── AddProductForm.jsx
│   │   └── EditProductModal.jsx
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
```

## Live Demo

https://inventory-tracker-nu.vercel.app

<img width="1909" height="701" alt="Screenshot 2026-03-12 093356" src="https://github.com/user-attachments/assets/dde0eb70-0f0b-4810-9f6f-07cc76949260" />
<img width="1913" height="802" alt="Screenshot 2026-03-12 093716" src="https://github.com/user-attachments/assets/fad436b4-c34f-4249-8f45-60fd7bac6543" />
<img width="1910" height="846" alt="Screenshot 2026-03-12 093750" src="https://github.com/user-attachments/assets/9d9e732c-f71c-4182-bf19-3c01a6fafac8" />
<img width="1900" height="785" alt="Screenshot 2026-03-12 093813" src="https://github.com/user-attachments/assets/ce4efffe-893c-48b3-836b-13f63a298e84" />
<img width="918" height="551" alt="Screenshot 2026-03-12 095459" src="https://github.com/user-attachments/assets/5fef21b4-aaf1-4d02-9c91-75236e17bc79" />
<img width="1162" height="197" alt="Screenshot 2026-03-12 095520" src="https://github.com/user-attachments/assets/9296e35e-abaf-4719-8eab-d1ed94fae4cf" />


