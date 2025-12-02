# FinanceTracker

A Java-based personal finance tracking application with SQLite database integration.

## Features

- Track financial transactions
- Persistent data storage using SQLite
- GUI-based interface for easy management
- Database support with JDBC driver

## Requirements

- Java 8 or higher
- SQLite JDBC driver (included: `sqlite-jdbc-3.49.1.0.jar`)

## Getting Started

### Running the Application

```bash
javac FinanceTracker.java
java FinanceTracker
```

### Project Structure

- `FinanceTracker.java` - Main application source code
- `finance.db` - SQLite database file
- `sqlite-jdbc-3.49.1.0.jar` - SQLite JDBC driver

## Building

Compile the Java source:

```bash
javac -cp sqlite-jdbc-3.49.1.0.jar FinanceTracker.java
```

Run with classpath:

```bash
java -cp .:sqlite-jdbc-3.49.1.0.jar FinanceTracker
```

## Database

The application uses SQLite for persistent data storage. The `finance.db` file is automatically created on first run.

## License

This project is open source and available under the MIT License.

## Author

Asif Shaik
