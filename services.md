# Project Filter

## Overview
The `filter` function is responsible for retrieving projects from the database based on specified filter criteria. These criteria include skills, materials, size, and level.

## Request Parameters
- **Skills**: A comma-separated list of skills.
- **Materials**: The materials required for the project.
- **Size**: The size of the project.
- **Level**: The level of difficulty of the project (e.g., beginner, advanced).

## Filtering Logic
- The function constructs a SQL query based on the provided filter parameters.
- It dynamically adds conditions to the query based on the presence of each filter parameter.
- Skills: Projects are filtered based on the presence of specific skills using the `FIND_IN_SET` function.
- Materials: Projects are filtered based on the presence of specific materials using the `FIND_IN_SET` function.
- Size: Projects are filtered based on the specified size.
- Level: Projects are sorted in ascending or descending order based on the level of difficulty.

## Execution
- Executes the constructed SQL query with the corresponding parameters.
- Retrieves projects from the database that match the filter criteria.
- Returns the filtered projects as a JSON response.

## Error Handling
- Handles internal server errors by returning a 500 status code with an error message.
- Handles cases where no projects match the filter criteria by returning a 404 status code with a corresponding message.

