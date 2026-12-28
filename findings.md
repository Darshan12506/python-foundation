# Day 7 findings

Name:
Mentor:

## Part 1: Requests and responses

| # | Method | URL | Status code | What came back (one line) |
|---|---|---|---|---|
| 1 | GET | `/products` | | |
| 2 | GET | `/products?category=fashion` | | |
| 3 | GET | `/products/P103` | | |
| 4 | GET | `/products/p103` | | |
| 5 | GET | `/products/P999` | | |
| 6 | GET | `/price-table/P103?qty=3` | | |
| 7 | GET | `/price-table/P103?qty=three` | | |
| 8 | POST | `/products/P106` | | |
| 9 | POST | `/products/P106` (again) | | |
| 10 | POST | `/products/P107` | | |
| 11 | PUT | `/products/P103` (full body) | | |
| 12 | PUT | `/products/P103` (price only) | | |
| 13 | PATCH | `/products/P101` | | |
| 14 | DELETE | `/products/P106` | | |
| 15 | DELETE | `/products/P106` (again) | | |

1. In request 2, is `category=fashion` a path parameter or a query parameter? How can you tell?
category=fashion is a query parameter because it comes after ? in the url.
2. Requests 8 and 9 send exactly the same thing. Why are the status codes different?
Request 8 gives 201 because the product is added while request 9 gives 400 because the same product ID already there
3. Requests 12 and 13 both send only a price. Why does one fail and the other work?
Request 12 fails because PUT requires all product details while request 13 works because PATCH updates only the price.
4. Request 7 gives 422 and request 10 gives 400. Both are client mistakes. What's the difference between them?
Request 7 gives 422 because the quantity is not an integer while request 10 gives 400 because required product details are missing.
5. What changed when you ran request 1 again after request 13?
After request 13 the price of P101 changed from 14999 to 13999 in the product list.

## Part 2: Inside a request and a response

1. In the **Curl** box of a POST request, write down the method, the URL, one header and the body.
method: POST, URL: /products/P106, header: Content-Type: application/json, body: {"name":"Gel Pen","category":"Stationery","price":49,"stock":100}
2. What is the first line of the `curl -i` output? What are its three parts?
the first line is HTTP/1.1 200 OK which contains the HTTP version status code and status message.
3. What is the `content-type` of the response? What does it tell the client?
The response content-type is application/json which tells the client that the response is in JSON format.
4. What status code did `DELETE /products` give, and why?
DELETE /products gave 404 because this route does not exist in the API.
5. Copy one line from the server's log and point out the method, the path and the status code.
Example:GET /products/P103 HTTP/1. 200 OK — method is GET path is /products/P103 and status code is 200.
6. In the browser's Network tab, what is the **Request Method** and **Status Code** of `/products/P103`?
7. `/products/P999` and `/productz` are both 404. Who wrote each message, and why are they different?

## Part 3: Exploring FastAPI

1. What does `--reload` do?
2. What is the difference between `/docs` and `/redoc`?
3. What is `/openapi.json`, and how is it related to `/docs`?
4. How does FastAPI decide whether a function parameter is a path parameter or a query parameter?
5. What happens if a query parameter has no default value and the URL doesn't include it? (Try `/search` with no `q` after you build Task 2.)
6. Write one thing you found in the FastAPI documentation that we didn't cover in class.
