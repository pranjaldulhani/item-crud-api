# Item CRUD API

Spring Boot REST API with full CRUD for an `Item` resource using in-memory storage (`ConcurrentHashMap`).

## Tech Stack
Java, Spring Boot, Spring Web, Maven

## How to Run
.\mvnw spring-boot:run

Server starts at http://localhost:8080

## Item Fields
| Field | Type |
|-------|------|
| id | Long (auto-generated) |
| name | String |
| price | double |

## Endpoints
| Method | URL | Description | Success Status |
|--------|-----|-------------|----------------|
| GET | /api/items | Get all items | 200 |
| GET | /api/items/{id} | Get item by id | 200 (404 if missing) |
| POST | /api/items | Create item | 201 |
| PUT | /api/items/{id} | Update item | 200 (404 if missing) |
| DELETE | /api/items/{id} | Delete item | 204 (404 if missing) |

## Sample Request Body
{"name": "Laptop", "price": 55000}

## Testing (Postman)

### Create item
![POST](screenshots/post.png)

### Get all items
![GET all](screenshots/get-all.png)

### Update item
![PUT](screenshots/put.png)

### Delete item
![DELETE](screenshots/delete.png)

### Get all after delete
![GET after delete](screenshots/get-after-delete.png)

## Author
Pranjal Dulhani