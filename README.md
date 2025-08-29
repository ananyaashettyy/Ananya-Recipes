#  Ananya Recipes

A full-stack recipe manager featuring Udupi & Mangalore cuisines, with searchable categories, veg/non-veg indicators, image uploads, and an admin panel for managing recipes.



---

##  Features

-  **25+ Recipe Categories** with 200+ recipes 
- 🟢 **Veg** and 🔴 **Non-Veg** visual indicators
-  **Image uploads** for each recipe
-  **Detailed recipe pages** with ingredients, steps, serving tips
-  **Search & filter** by category
-  **Admin Panel** for adding & managing recipes
-  
  > (Planned)* Admin authentication (email, username, password)

---

##  Tech Stack

- **Frontend:** Vite + React (TypeScript/JavaScript)
- **Backend:** Node.js, Express
- **Uploads:** Multer (local disk; cloud planned)
- **Styling:** CSS 



---

##  Installation & Setup

### 1️. Clone the repository

```bash

git clone https://github.com/ananyaashettyy/flavors-of-coast.git
```
```bash
cd flavors-of-coast
```

### 2️. Backend setup

```bash
cd backend
```

```bash
# Initialize if needed
npm init -y
```

```bash
# Install dependencies
npm install express cors body-parser multer dotenv
```


```bash
# Start the server
node server.js
# or if you have nodemon
npx nodemon server.js
```

Backend runs by default at: **http://localhost:5000**  

API Endpoints:

GET /api/recipes → Fetch all recipes

POST /api/recipes → Add new recipe (with image)
---

### 3️. Frontend setup

Open a new terminal tab/window:

```bash
cd frontend
```

```bash
# Install dependencies
npm install
```

```bash
# Start the dev server
npm run dev
```

Frontend dev server: **http://localhost:5173**  

 **Access the Application**  

Frontend: **http://localhost:5173**  
Admin Panel: **http://localhost:5173/admin** (Add & manage recipes)
##  Display


<img width="1892" height="814" alt="Screenshot 2025-08-29 195049" src="https://github.com/user-attachments/assets/0b75d880-5035-4536-9b9a-97aa4c8990de" />

<img width="1888" height="848" alt="Screenshot 2025-08-29 195105" src="https://github.com/user-attachments/assets/73435fc3-e5ea-4fa0-93cd-d66ad6b49a2d" />

<img width="1857" height="849" alt="Screenshot 2025-08-29 195142" src="https://github.com/user-attachments/assets/39eb6475-4c8f-49de-bfec-9ee2063d7e0e" />


<img width="1890" height="834" alt="Screenshot 2025-08-29 195218" src="https://github.com/user-attachments/assets/40be741a-c055-4137-b96d-3387d345caa4" />

<img width="1650" height="777" alt="Screenshot 2025-08-29 195227" src="https://github.com/user-attachments/assets/5d4df85c-6b30-4c00-bae2-cd5c13b9b9d4" />



##  Planned Features

- Admin authentication (email, username, password)
- Cloud image uploads (AWS S3 / Cloudinary)
- Pagination for recipes
- Filter by multiple categories



##  License

This project is open source under the **MIT License**.  
You are free to use, modify, and distribute this software with attribution.  

```text
MIT License

Copyright (c) 2025 Ananya R Shetty

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

[...rest of MIT License text...]
```
