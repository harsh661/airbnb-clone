# Airbnb Clone - Next.js App

This is a repository for an Airbnb clone built using Next.js, a popular React framework for server-side rendering and static site generation. The app aims to replicate the core functionality and user experience of the Airbnb website, allowing users to search for accommodations, view listing details, make bookings, and manage their bookings.

## Features

- **Accommodation Search**: Users can search for accommodations by specifying location, dates, number of guests, and other filters.
- **Listing Details**: Detailed information about each listing, including photos, description, amenities, pricing, and availability.
- **Booking**: Users can book accommodations by selecting the desired dates and completing the booking process.
- **User Authentication**: Users can sign up, log in, and manage their profile information.
- **Booking Management**: Users can view and manage their bookings, including viewing upcoming and past bookings, cancelling bookings, and leaving reviews.
- **Host Experience**: Users can become hosts and list their accommodations for others to book.
- **Payment Integration**: Integration with a payment gateway to handle secure online payments for bookings.

## Contributing

Contributions to this project are welcome. Here are some ways you can contribute:

    Report issues and bugs by creating GitHub issues.
    Suggest new features or improvements.
    Submit pull requests to fix issues or add new features.

## Acknowledgements

This project is inspired by and built as a clone of the Airbnb website. Special thanks to the Airbnb team for their great work.

## Requirements

Before you begin, ensure you have the following installed:

- **Node.js**: (version >= 14)
- **npm** or **yarn**: Package manager
- **MongoDB**: Database for storing data
- **Next.js**: React framework for server-side rendering and static site generation

## Installation (Ubuntu)

Follow these steps to set up the project on an Ubuntu machine:

1.  **Install MongoDB:**

    ```shell
    sudo apt update
    sudo apt install mongodb
    ```

2.  **Start MongoDB service:**

    ```shell
    sudo systemctl start mongodb
    ```

3.  **Clone the repository:**

    ```shell
    git clone <repository-url>
    cd airbnb-clone
    ```

4.  **Install dependencies:**

    Using npm:

    ```shell
    npm install
    ```

    Or using yarn:

    ```shell
    yarn install
    ```

5.  **Configure environment variables:**

    Create a `.env` file in the project root directory. You can use the `.env.example` file as a template.  Make sure to configure your MongoDB connection string.

6.  **Run the application:**

    ```shell
    npm run dev
    ```

    Or using yarn:

    ```shell
    yarn dev
    ```

7. **Access the application:**

    Open your web browser and navigate to `http://localhost:3000` to access the application.
