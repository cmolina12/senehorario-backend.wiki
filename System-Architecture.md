Senéhorario’s backend is structured for clarity, modularity, and speed, making it both easy to extend and robust under real-world student usage. Here’s how the main components fit together:

---

## High-Level Overview

The backend is built with Spring Boot, following a layered architecture:

- **Controllers:** Handle HTTP requests and responses.
- **Services:** Contain business logic, data transformation, and API integration.
- **Domain Models:** Represent core concepts (courses, sections, meetings).
- **API Models:** Map directly to the external API’s response structure.
- **Configuration:** Sets up beans and integrations (e.g., HTTP clients).

---

## Component Breakdown

### Controller Layer
- **CourseController:**  
  Exposes endpoints for searching courses, retrieving course details, and listing sections. Handles mapping between HTTP requests and service calls.
- **ScheduleController:**  
  Handles schedule generation requests. Accepts lists of sections and returns all possible non-conflicting schedules.

### Service Layer
- **CourseService:**  
  - Fetches raw course data from the Universidad de los Andes public API using `RestTemplate`.
  - Transforms API data into internal domain models.
  - Provides search, filtering, and mapping logic.
  - Handles professor name normalization and meeting parsing.
- **ScheduleService:**  
  - Implements the core backtracking algorithm to generate all valid, non-overlapping schedules from candidate sections.
  - Validates input for completeness and correctness.
  - Encapsulates conflict detection logic for class meetings.

### Domain Layer
- **Course:**  
  Represents a course with a code, title, and its available sections.
- **Section:**  
  Represents a specific offering of a course, including NRC, term, schedule, and instructors.
- **Meeting:**  
  Encapsulates a single class meeting (day, time, location) for a section.

### Models (API Mapping)
- **ApiCourse, Instructor, Schedule, Attr:**  
  Mirror the external API’s JSON structure, making it easy to deserialize and map to domain objects.

### Configuration
- **RestConfig:**  
  Exposes a `RestTemplate` bean for HTTP requests, allowing easy mocking and testing.

---

## Data Flow

1. **Course Search:**  
   - Client calls `/api/courses?nameInput=...`
   - `CourseController` delegates to `CourseService`, which fetches and processes external API data into internal models.
   - Results are returned as either raw API objects or mapped domain objects.

2. **Schedule Generation:**  
   - Client POSTs to `/api/schedules` with lists of candidate sections.
   - `ScheduleController` calls `ScheduleService`, which runs the backtracking algorithm to find all valid schedules.
   - The service returns every possible schedule that fits the student’s constraints (no time conflicts).

3. **Section Lookup:**  
   - Client calls `/api/courses/{code}/sections` to get all sections for a specific course.

---

## Key Design Decisions

- **Layered separation** keeps HTTP, business logic, and data models cleanly separated.
- **Backtracking algorithm** in `ScheduleService` is optimized for speed and correctness, ensuring students see all possible valid schedules instantly.
- **API model mapping** allows rapid adaptation if the external university API changes.
- **Stateless architecture**: No persistent state is kept between requests, making it scalable and easy to deploy.

---

## Integration Points

- **External API:**  
  All course data is fetched live from the Universidad de los Andes public API using `RestTemplate`.
- **Frontend:**  
  Exposes REST endpoints designed for easy consumption by web or mobile clients.

