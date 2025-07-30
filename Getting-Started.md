This section will get you up and running with the Senéhorario backend quickly and smoothly. Follow the steps below to set up your development environment and verify that everything is working as expected.

## Prerequisites

• Java 17 or higher  
• Maven 3.8 or higher  
• Git  

## Cloning the Repository

```bash
git clone https://github.com/cmolina12/senehorario-backend.git
cd senehorario-backend
```

## Building the Project

```bash
mvn clean install
```

## Running Locally

```bash
mvn spring-boot:run
```

Once started, the backend will be available at `http://localhost:8080`.

## Verifying Your Setup: Example API Request

To confirm your Senéhorario backend is functioning correctly, try fetching course data with the following command:

```bash
curl 'http://localhost:8080/api/courses?nameInput=IIND3221'
```

This request queries the backend for all available sections of the course “Logística” (IIND3221). A successful response should return a JSON array containing detailed information about each section, including NRC, credits, instructors, schedule, and seat availability.

**Sample response:**
```json
[
  {
    "llave": "11060202519",
    "nrc": "11060",
    "course": "3221",
    "section": "1",
    "credits": "3",
    "title": "LOGÍSTICA",
    "maxenrol": "70",
    "enrolled": "62",
    "term": "202519",
    "schedules": [
      {
        "time_ini": "0900",
        "time_fin": "1050",
        "classroom": ".B_401",
        "m": "M",
        "j": "J",
        "date_ini": "2025-06-03 00:00:00",
        "date_fin": "2025-07-26 00:00:00",
        "building": ".Bloque B"
      }
    ],
    "instructors": [
      {
        "name": "MARTINEZ CONTRERAS JOHANA MILENA",
        "ind": "Y"
      }
    ],
    "seatsavail": "8",
    "campus": "CAMPUS PRINCIPAL"
  }
  // ... more sections
]
```

Each entry provides all relevant details for a particular section, making it easy to verify that your backend is correctly interfacing with the university’s course data.

## Troubleshooting

• If you encounter port conflicts, ensure nothing else is running on 8080.  
• For Java or Maven errors, check your versions with `java -version` and `mvn -version`.  
• Still stuck? See the [FAQ & Troubleshooting](FAQ-Troubleshooting) page.

---

You’re now ready to explore or contribute to Senéhorario. For further details on system architecture and API endpoints, continue to the next sections.