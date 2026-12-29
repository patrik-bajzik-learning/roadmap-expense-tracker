# Expense Tracker

A command-line expense tracking application built with Java,
Spring Boot, and Maven as part of the Roadmap.sh backend
learning path.

**Original assignment:**
[Expense Tracker](https://roadmap.sh/projects/expense-tracker)

## Features

- Add expenses with a description and amount.
- Delete expenses by ID.
- Update expense amounts by ID.
- List recorded expenses.
- Calculate total expenses.
- Calculate expense summaries by month or year.
- Persist expense records in a local JSON file.

## Technology Stack

| Technology | Purpose |
| --- | --- |
| Java 21 | Application development |
| Spring Boot 3.4.4 | Application framework |
| Maven | Build and dependency management |
| Jackson | JSON serialization and deserialization |
| JUnit | Basic application context testing |

## Prerequisites

- Java Development Kit (JDK) 21
- Internet connection for the initial dependency download

The Maven Wrapper is included in the repository. A separate
Maven installation is not required.

## Build

```bash
./mvnw clean package
```

## Usage

Run the application using the generated executable JAR:

```bash
java -jar target/expense-tracker-0.0.1-SNAPSHOT.jar --help
```

For convenience, define a temporary shell function:

```bash
expense-tracker() {
    java -jar target/expense-tracker-0.0.1-SNAPSHOT.jar "$@"
}
```

The following commands assume that the shell function has
been defined and that the current directory is the project root.

### Add expenses

```bash
expense-tracker add --description "Lunch" --amount 12
expense-tracker add --description "Snack" --amount 5
```

### List expenses

```bash
expense-tracker list
```

### Update an expense

```bash
expense-tracker update --id 1 --amount 20
```

### Delete an expense

```bash
expense-tracker delete --id 1
```

### Expense summaries

```bash
expense-tracker summary
expense-tracker summary --month 4
expense-tracker summary --year 2025
```

## Data Storage

Expenses are stored in an `expenses.json` file in the
current working directory.

Each expense contains an ID, date, description, and amount.
The application creates the file automatically when required.

The generated data file is excluded from version control.

## Tests

```bash
./mvnw test
```

The original project includes a basic Spring Boot application
context test, rather than a comprehensive functional test suite.

## Known Limitations

- Expense categories are not implemented.
- Expense calculations use integer amounts.
- Expense IDs are reassigned after deletion.
- Monthly summaries are not restricted to a particular year.
- Argument parsing and input validation are limited.

## Project Status

This project was developed as a learning exercise in 2025.

The original implementation and Git history have been
recovered from the historical backend monorepo.

The project is archived and is no longer actively maintained.

## License

This project is licensed under the [MIT License](LICENSE).

## Author

Patrik Bajzík

- [GitHub](https://github.com/patrik-bajzik)
- [Website](https://www.patrikbajzik.sk/)
