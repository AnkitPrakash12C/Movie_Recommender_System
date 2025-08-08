# Movie Recommender System

A content-based movie recommendation system built with Python and Streamlit, containerized using Docker.

## Prerequisites

- Docker installed on your system
- Git (optional, for cloning the repository)

## Building the Docker Image

1. Clone this repository (if you haven't already):
```bash
git clone <repository-url>
cd Movie_Recommender_System
```

2. Build the Docker image:
```bash
docker build -t movie-recommender .
```

## Running the Container

Run the container with the following command:
```bash
docker run -p 8501:8501 movie-recommender
```

The application will be available at:
- http://localhost:8501

## Features

- Content-based movie recommendations
- Movie poster display
- User-friendly web interface
- Real-time recommendations

## Data

The system uses:
- IMDB 5000 Movies Dataset
- IMDB 5000 Credits Dataset
- The Movie Database (TMDB) API for movie posters 