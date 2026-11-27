# Groupie Tracker

Welcome to Groupie Tracker! In this project, we explore how external APIs can be integrated into a web application to collect, process and display information dynamically.

Groupie Tracker is a web platform developed using Go that retrieves information about musical artists and bands through an external RESTful API. It allows users to explore artists, discover band members, view album information and follow concert locations and dates.

## Objectives

The main objective of this project is to develop a web application that communicates with an external API and presents the retrieved information through an organized and interactive interface.

By completing this project, we gain practical experience working with APIs, handling JSON data, building web servers, managing HTTP requests and dynamically displaying information using Go templates.

## Introduction

Groupie Tracker uses an external RESTful API to retrieve information about musical artists and their concert details.

The application processes the retrieved data and presents it in a user-friendly interface, allowing visitors to explore different bands and discover information about their music and performances.

The application includes the following features:

- **Artist Catalogue:** Displays available artists and bands in a responsive card layout, including their creation years and member counts.
- **Artist Profiles:** Provides individual information about each band, including its members and concert details.
- **Concert Information:** Displays tour-related information organized by locations and dates.
- **Search Functionality:** Allows users to filter artists using different criteria, including artist names, member names, creation years and first album release dates.
- **HTTP GET Requests:** Uses native HTML forms and HTTP GET requests to process search queries without requiring JavaScript.
- **Error Handling:** Includes custom error pages for different HTTP errors, including 400, 404, 405 and 500.
- **Panic Recovery:** Implements recovery middleware to prevent unexpected application panics from crashing the server.
- **Connection Management:** Uses connection timeouts to improve server reliability.
- **Template Management:** Uses buffered template execution to handle webpage rendering safely.

## API Integration

The project communicates with an external RESTful API to retrieve musical information.

The application processes the received data and organizes it into structured information that can be displayed through the web interface.

The API provides information related to:

- Artists and bands.
- Band members.
- Creation dates.
- First album release dates.
- Concert locations.
- Concert dates.

## Technologies Used

- **Go (Golang):** Backend development and application logic.
- **RESTful API:** Retrieving external artist and concert information.
- **HTTP:** Handling communication between the browser and the server.
- **HTML:** Structuring the web pages and displaying information.
- **CSS:** Styling the application interface.
- **JSON:** Processing structured data received from the API.

## Project Structure

The application follows a modular structure that separates the server, API communication, templates and other application components.

```text
groupie-tracker/
│
├── cmd/
│   └── server/
│       └── main.go
│
├── internal/
│   ├── server/
│   ├── handlers/
│   └── ...
│
├── templates/
│
├── static/
│
├── go.mod
└── README.md
```

## Requirements

- Go 1.22 or higher.
- Only Go standard library packages are used.
- An active internet connection is required to retrieve information from the external API.

## Usage

Make sure to run the application from the root directory of the project.

### 1. Start the Server

Run the following command:

```bash
go run ./cmd/server/main.go
```

### 2. Open the Web Application

Once the server has started, open your browser and navigate to the local address and port configured by the application.

### 3. Explore the Application

- Browse the available artists and bands.
- Select an artist to view their profile.
- Explore band members and album information.
- Discover concert locations and dates.
- Use the search functionality to find artists based on different criteria.

## What We Learned

Throughout this project, we gained practical experience with:

- Working with external RESTful APIs.
- Understanding API requests and responses.
- Processing JSON data.
- Building web servers using Go.
- Handling HTTP methods and requests.
- Working with HTML templates.
- Implementing search and filtering functionality.
- Managing errors and application recovery.
- Organizing code using a modular structure.
- Improving application reliability and server performance.

## Team Members

This project was developed collaboratively by:

- **Fatima Alsubait** (Team Leader)
- Sheikha Alajmi
- Lujayn Saleh

