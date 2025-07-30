This section documents all publicly available endpoints in the Senéhorario backend. Each endpoint includes the HTTP method, path, required parameters, request/response examples, and a short description of its purpose.

---

## 1. Get Raw Course Sections

**Endpoint:**  
`GET /api/courses?nameInput={courseCode}`

**Description:**  
Fetches raw course section data from the Universidad de los Andes public API, mapped directly to the external format.

**Request Example:**

```bash
curl 'http://localhost:8080/api/courses?nameInput=IIND2501'
```

**Response Example:**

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
        "ptrm": "1",
        "ptrmdesc": "16 SEMANAS",
        "seatsavail": "7",
        "campus": "CAMPUS PRINCIPAL",
        "projenrl": "0",
        "schedules": [
            {
                "time_ini": "0630",
                "time_fin": "0750",
                "classroom": "- -",
                "m": "M",
                "j": "J",
                "date_ini": "2025-08-04 00:00:00",
                "date_fin": "2025-11-29 00:00:00",
                "building": "- -",
                "patron": "2"
            }
        ],
        "instructors": [
            {
                "name": "CASTRO TORRES SOFIA VALENTINA",
                "ind": "Y"
            }
        ],
        "levele": "PRE",
        "comments": null,
        "attr": [],
        "class": "IIND"
    }
    // ... more sections
]
```

---

## 2. Get Domain Courses

**Endpoint:**  
`GET /api/courses/domain?nameInput={courseCode}`

**Description:**  
Returns a cleaner, domain-specific representation of courses and their sections, with schedule and professor info in a more user-friendly format.

**Request Example:**

```bash
curl 'http://localhost:8080/api/courses/domain?nameInput=IIND3221'
```

**Response Example:**

```json
[
    {
        "code": "IIND3221",
        "title": "LOGÍSTICA",
        "sections": [
            {
                "nrc": "11060",
                "sectionId": "1",
                "term": "202519",
                "ptrm": "1",
                "campus": "CAMPUS PRINCIPAL",
                "meetings": [
                    {
                        "day": "TUESDAY",
                        "start": "09:00:00",
                        "end": "10:50:00",
                        "location": ".Bloque B .B_401"
                    }
                ],
                "professors": [
                    "JOHANA MILENA MARTINEZ CONTRERAS"
                ]
            }
            // ... more sections
        ]
    }
    // ... more courses
]
```

---

## 3. Get Sections by Course Code

**Endpoint:**  
`GET /api/courses/{code}/sections`

**Description:**  
Returns all sections for a specific course code, formatted as domain Section objects.

**Request Example:**

```bash
curl 'http://localhost:8080/api/courses/IIND3400/sections'
```

**Response Example:**

```json
[
    {
        "nrc": "10752",
        "sectionId": "1",
        "term": "202520",
        "ptrm": "1",
        "campus": "CAMPUS PRINCIPAL",
        "meetings": [
            {
                "day": "TUESDAY",
                "start": "09:30:00",
                "end": "10:50:00",
                "location": "- - - -"
            }
        ],
        "professors": [
            "JULIO ERNESTO VILLARREAL NAVARRO"
        ]
    }
    // ... more sections
]
```

---

## 4. Generate All Possible Schedules

**Endpoint:**  
`POST /api/schedules`

**Description:**  
Accepts a list of lists of Section objects (candidates) and returns all possible, non-conflicting schedules using the backend’s backtracking algorithm.

**Request Example:**

```bash
curl -X POST 'http://localhost:8080/api/schedules' \
  -H 'Content-Type: application/json' \
  -d '[ [ { "nrc": "11176", "sectionId": "1", ... }, { "nrc": "11680", "sectionId": "2", ... } ], [ { "nrc": "38959", ... }, ... ] ]'
```

_(Replace … with the full section objects.)_

**Response Example:**

```json
[
    [
        {
            "nrc": "11176",
            "sectionId": "1",
            "term": "202520",
            "ptrm": "1",
            "campus": "CAMPUS PRINCIPAL",
            "meetings": [
                {
                    "day": "WEDNESDAY",
                    "start": "08:00:00",
                    "end": "10:50:00",
                    "location": "- - - -"
                }
            ],
            "professors": [
                "GABRIEL ANDRES DUQUE MILDENBERG"
            ]
        },
        {
            "nrc": "38959",
            "sectionId": "A",
            "term": "202520",
            "ptrm": "1",
            "campus": "CAMPUS PRINCIPAL",
            "meetings": [
                {
                    "day": "TUESDAY",
                    "start": "08:00:00",
                    "end": "09:20:00",
                    "location": "- - - -"
                }
            ],
            "professors": [
                "JOHANA MILENA MARTINEZ CONTRERAS"
            ]
        }
    ]
    // ... more valid schedules (each is a list of non-conflicting sections)
]
```

---

## Notes

- All endpoints return JSON.
- For schedule generation, the input is a two-dimensional array of Section objects: each outer array represents a single course, and each inner array contains the different section options selected for that course. The backend then computes all valid, non-conflicting combinations across the selected courses.
- If no data is found, endpoints return HTTP 204 No Content. The only exception is the schedule endpoint, which returns an empty array when no plausible schedules are found.

---

**For more details on the data models, see the Domain Model section.**