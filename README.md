# MovieApplication

A Java-based web application for managing and browsing a movie collection. Built with Java Servlets, JSP, and SQLite database.

## Features

- **Browse Movies**: View all movies in the collection with sorting capabilities
- **Search Movies**: Search for movies by title
- **Add Movies**: Add new movies to the database with title, director, length, and poster image
- **Sort Collection**: Sort movies by title, director, or length
- **Excel Import**: Populate the database from Excel spreadsheets
- **Responsive UI**: Bootstrap-based responsive design

## Tech Stack

- **Backend**: Java 8, Servlets 3.0
- **Frontend**: JSP, JSTL, HTML5, CSS3, Bootstrap
- **Database**: SQLite
- **Build Tool**: Maven
- **Libraries**:
  - Apache POI (Excel file processing)
  - Google Guava (Utility functions)
  - Log4j (Logging)
  - JUnit (Testing)

## Project Structure

```
MovieApplication/
├── src/
│   └── main/
│       └── java/
│           └── edu/cvtc/web/
│               ├── comparators/       # Sorting comparators
│               │   ├── DirectorComparator.java
│               │   ├── LengthComparator.java
│               │   └── TitleComparator.java
│               ├── dao/               # Data Access Objects
│               │   ├── MovieDao.java
│               │   └── impl/
│               │       ├── MovieDaoException.java
│               │       └── MovieDaoImpl.java
│               ├── model/             # Domain models
│               │   └── Movie.java
│               ├── servlets/          # Controllers
│               │   ├── AddMovieController.java
│               │   ├── PopulateDatabaseController.java
│               │   ├── SearchController.java
│               │   └── ViewAllController.java
│               └── util/              # Utilities
│                   ├── DBUtility.java
│                   └── WorkbookUtility.java
├── WebContent/
│   ├── includes/                      # Reusable JSP components
│   │   ├── footer.jsp
│   │   ├── nav.jsp
│   │   ├── scripts.jsp
│   │   └── styles.jsp
│   ├── addMovie.jsp
│   ├── error.jsp
│   ├── index.jsp
│   ├── search.jsp
│   ├── success.jsp
│   └── view-all.jsp
├── pom.xml
└── movie.sql
```

## Prerequisites

- Java JDK 8 or higher
- Apache Maven 3.x
- Apache Tomcat 8.x or compatible servlet container

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/dootbin/MovieApplication.git
   cd MovieApplication
   ```

2. Build the project with Maven:
   ```bash
   mvn clean package
   ```

3. Deploy the generated WAR file to your servlet container:
   ```bash
   cp target/MovieApplication_bmiles-0.0.1-SNAPSHOT.war $TOMCAT_HOME/webapps/
   ```

4. Start the servlet container and access the application at:
   ```
   http://localhost:8080/MovieApplication_bmiles/
   ```

## Usage

### Browse Movies
Navigate to the "View All" page to see all movies in the collection. Use the sorting options to organize by title, director, or length.

### Add a Movie
Fill out the form on the "Add Movie" page with:
- Movie title
- Director name
- Length (in minutes)
- Poster image URL (optional)

### Search
Use the search functionality to find specific movies by title.

### Import from Excel
Use the "Populate Database" feature to bulk import movies from an Excel spreadsheet.

## API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/ViewAll` | GET | Retrieve all movies |
| `/ViewAll?sortType=title` | GET | Retrieve movies sorted by title |
| `/AddMovie` | POST | Add a new movie |
| `/Search?title=` | GET | Search movies by title |
| `/PopulateDatabase` | POST | Import movies from Excel |

## License

This project is available for educational purposes.
