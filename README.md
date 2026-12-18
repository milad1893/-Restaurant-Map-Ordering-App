#•	Restaurant Map & Ordering App

A WPF-based desktop application developed for a restaurant to support food ordering and delivery operations. The application integrates API-based authentication and interactive map functionality to assist with managing delivery-related geographic information.

## Features

- **User Authentication:** Secure login functionality using username and password.
- **CAPTCHA Verification:** Retrieves and displays CAPTCHA images through API integration.
- **Interactive Map:** Displays geographic locations using GMap.NET.
- **City Search:** Allows searching for cities and navigating to their geographic locations.
- **Geographic Area Management:** Supports loading and managing city areas for delivery operations.
- **API Integration:** Communicates with backend services to retrieve authentication and application data.
- **Asynchronous Processing:** Uses asynchronous commands to handle API requests without blocking the user interface.
- **MVVM Architecture:** Separates application logic, data, and presentation layers.

## Technologies Used

- C#
- .NET
- WPF (Windows Presentation Foundation)
- CommunityToolkit.Mvvm
- MVVM Architecture
- GMap.NET
- REST API
- Data Binding
- Async/Await

## Application Modules

### 1. Authentication Module

Provides user login functionality through backend API integration.

- Username and password authentication.
- CAPTCHA retrieval and display.
- Asynchronous login requests.
- Authentication response handling.

### 2. Map and Delivery Area Module

Provides map-based functionality to support restaurant delivery operations.

- Interactive map visualization.
- City search and geographic positioning.
- Loading and displaying geographic areas.
- Map integration using GMap.NET and OpenStreetMap.

## Application Screenshots

![Restaurant Application Demo](application-demo.png)

## Architecture

The application follows the MVVM (Model-View-ViewModel) architectural pattern to separate UI components from application logic and improve maintainability.

## Repository Contents

This repository contains project documentation and demonstration screenshots only. The original source code is not publicly available due to company confidentiality requirements.
