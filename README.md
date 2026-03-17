# Ticketing System Frontend

A Ticketing Management System built with React, Vite, MUI. This application allows users to manage tickets, view real-time updates through Socket.io, and handle user administration.

I built this project to gain a basic understanding of socket.io and its integration with React.

## You can find the backend repo at:
https://github.com/AryanAguiar/ticketing-backend

## Tech Stack

- **Framework**: [React 19](https://react.dev/)
- **Build Tool**: [Vite 7](https://vitejs.dev/)
- **UI Library**: [Material UI (MUI) 7](https://mui.com/)
- **State Management**: [Redux Toolkit](https://redux-toolkit.js.org/)
- **Routing**: [React Router 7](https://reactrouter.com/)
- **Real-time**: [Socket.io Client](https://socket.io/docs/v4/client-api/)
- **Formik/Yup**: For form management and validation.
- **Axios**: For API requests.

## Setup and Installation

1.  **Clone the repository**:
    ```bash
    git clone <repository-url>
    cd ticketing_frontend
    ```

2.  **Install dependencies**:
    ```bash
    npm install
    ```

3.  **Environment Variables**:
    Create a `.env` file in the root directory and add your API URL:
    ```env
    VITE_API_URL=http://localhost:5000/api
    ```

4.  **Run the development server**:
    ```bash
    npm run dev
    ```

    The application will be available at `http://localhost:5173`.

