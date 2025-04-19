### Database Schema

The following diagram illustrates the schema of the database:

![Database Schema](https://github.com/jeffscottbrown/gratefuldeadshows/blob/main/schema.png)

The data provided in the application was sourced from 
[github.com/jefmsmit/gdshowsdb](https://github.com/jefmsmit/gdshowsdb).

## Automated Tests

### Running The Tests

When running the automated tests, optionally you may specify the output
file to write code coverage results to.

```bash
go test -coverprofile=./coverage.out ./...
```

You may verify that the code coverage satisfies the requirements configured
in this application.

```bash
go tool go-test-coverage --config=./.testcoverage.yml
```

You may view the generated test coverage report.

```bash
go tool cover -html=coverage.out
```
