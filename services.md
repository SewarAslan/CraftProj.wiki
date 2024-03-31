# Project Filter(filter.js)
The `filter` function is responsible for retrieving projects from the database based on specified filter criteria. These criteria include skills, materials, size, and level.
## Request Parameters
- **Skills**: Comma-separated list of skills.
- **Materials**: Required materials for the project.
- **Size**: Size of the project.
- **Level**: Difficulty level of the project (e.g., beginner, advanced).

## Filtering Logic
- Constructs a SQL query dynamically based on provided filter parameters.
- Filters projects based on skills and materials using `FIND_IN_SET` function.
- Sorts projects by level in ascending or descending order.
## URL Structure
- Filter criteria passed as query parameters in the URL.
- Example: `/projects/filter?skills=JavaScript,HTML&materials=Wood&size=Large&level=beginner`


# notification (notification.js)

