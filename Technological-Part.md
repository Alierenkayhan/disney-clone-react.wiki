<img align="left" src="https://github.com/Alierenkayhan/Alierenkayhan/raw/main/images/image/image.png" alt="Alierenkayhan" width ="100%" height = "auto"/></p>

# <h1 align="center" > Disney Clone with React  </h1>

## 👾  Built With

* <img align="left" src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" /> 
* <img align="left" src="https://img.shields.io/badge/Vite-B73BFE?style=for-the-badge&logo=vite&logoColor=FFD62E" /> 
* <img align="left" src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" /> 
* <img align="left" src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" /> 


<!-- GETTING STARTED -->
## 🏁 Getting Started

### 💡Prerequisites
  ```sh
  React
  Vite.js
  Tailwind css
  VS Code
  ```

### ⚙️ Installation

1. To Get Started, Fork this repository to your GitHub account:
2. Clone the repo from your account using:
   ```sh
   git clone https://github.com/Alierenkayhan/disney-clone-react.git
   ```
3. Open the project on Vs Code and go to the project directory 
   ```sh
   cd disney-clone-react
   ```
4. Open it in terminal and install required packages
   ```sh
   npm i
   ```
5. Create .env file in the root and don't forget to add .env to .gitignore
   ```sh
   VITE_REACT_APP_API_KEY = "YOUR API KEY"
   ```
6. Run the server
   ```sh
   npm run dev
   ```

See the [open issues](https://github.com/Alierenkayhan/disney-clone-react/issues) for a full list of proposed features (and known issues).

### 🦎 Environment Variables
To run this project you will need to add the following environment variables to your GlobalApi.jsx file

`API_KEY`

### 💡 API Usage
#### Fetch all items

```http
  GET /api/items
```

| Parameter | Type     | Explanation                |
| :-------- | :------- | :------------------------- |
| `api_key` | `string` | **Necessary**. Your API key. |

#### Fetch item

```http
  GET /api/items/${id}
```

| Parameter | Type     | Explanation                       |
| :-------- | :------- | :-------------------------------- |
| `id`      | `string` | **Necessary**. Key value of the item to be called |

 
