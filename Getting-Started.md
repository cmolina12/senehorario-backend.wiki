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
curl 'http://localhost:8080/api/courses?nameInput=IIND2501'
```

This request queries the backend for all available sections of the course “Modelado en Optimización” (IIND2501). A successful response should return a JSON array with detailed information for each section, including NRC, credits, instructors, schedule, and seat availability.

**Sample response:**

```json
[
  {
    "llave": "77397202520",
    "nrc": "77397",
    "course": "2501",
    "section": "A",
    "credits": "3",
    "title": "MODELADO EN OPTIMIZACIÓN",
    "maxenrol": "40",
    "enrolled": "33",
    "term": "202520",
    "schedules": [
      {
        "time_ini": "0630",
        "time_fin": "0750",
        "classroom": "- -",
        "m": "M",
        "j": "J",
        "date_ini": "2025-08-04 00:00:00",
        "date_fin": "2025-11-29 00:00:00",
        "building": "- -"
      }
    ],
    "instructors": [
      {
        "name": "CASTRO TORRES SOFIA VALENTINA",
        "ind": "Y"
      }
    ],
    "seatsavail": "7",
    "campus": "CAMPUS PRINCIPAL"
  },
  {
    "llave": "77698202520",
    "nrc": "77698",
    "course": "2501",
    "section": "B",
    "credits": "3",
    "title": "MODELADO EN OPTIMIZACIÓN",
    "maxenrol": "40",
    "enrolled": "36",
    "term": "202520",
    "schedules": [
      {
        "time_ini": "1530",
        "time_fin": "1650",
        "classroom": "- -",
        "i": "I",
        "v": "V",
        "date_ini": "2025-08-04 00:00:00",
        "date_fin": "2025-11-29 00:00:00",
        "building": "- -"
      }
    ],
    "instructors": [
      {
        "name": "MEDAGLIA GONZALEZ ANDRES LEONARDO",
        "ind": "Y"
      }
    ],
    "seatsavail": "4",
    "campus": "CAMPUS PRINCIPAL"
  },
  {
    "llave": "77699202520",
    "nrc": "77699",
    "course": "2501",
    "section": "C",
    "credits": "3",
    "title": "MODELADO EN OPTIMIZACIÓN",
    "maxenrol": "42",
    "enrolled": "42",
    "term": "202520",
    "schedules": [
      {
        "time_ini": "0930",
        "time_fin": "1050",
        "classroom": "- -",
        "i": "I",
        "v": "V",
        "date_ini": "2025-08-04 00:00:00",
        "date_fin": "2025-11-29 00:00:00",
        "building": "- -"
      }
    ],
    "instructors": [
      {
        "name": "GOMEZ CASTRO CAMILO HERNANDO",
        "ind": "Y"
      }
    ],
    "seatsavail": "0",
    "campus": "CAMPUS PRINCIPAL"
  }
  // ...more sections
]
```

Each entry provides all relevant details for a particular section, making it easy to verify that your backend is correctly interfacing with the university’s course data.

## Troubleshooting

• If you encounter port conflicts, ensure nothing else is running on 8080.  
• For Java or Maven errors, check your versions with `java -version` and `mvn -version`.  
• Still stuck? See the [FAQ & Troubleshooting](FAQ-Troubleshooting) page.

---

You’re now ready to explore or contribute to Senéhorario. For further details on system architecture and API endpoints, continue to the next sections.