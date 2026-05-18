---
topic: "Building Your First API - Step by Step"
created: "2026-05-05"
tags: ["api", "tutorial", "backend", "python", "flask"]
---

# Building Your First API

A practical guide to building a simple API from scratch using Python and Flask, moving from zero to a working API.

## Why Build an API?

APIs enable:
- **Different applications to communicate** with each other
- **Mobile apps to fetch data** from servers
- **Third-party service integration** into your application
- **Decoupling frontend and backend** for independent development

## Prerequisites

- Python installed on your machine
- Basic Python knowledge
- A code editor (VS Code recommended)
- Terminal/Command prompt

## Step 1: Set Up Your Development Environment

### Install Python
Download from [python.org](https://www.python.org/downloads/)

### Install Flask
Open your terminal and run:
```bash
pip install Flask
```

### Verify Installation
```bash
python --version
pip list | grep Flask
```

## Step 2: Create Your First API

### Create Project Structure
```bash
mkdir my-first-api
cd my-first-api
```

### Import Libraries
Create a file called `app.py`:

```python
from flask import Flask, jsonify, request

app = Flask(__name__)
```

## Step 3: Create Sample Data

```python
# In-memory data store
books = [
    {'id': 1, 'title': '1984', 'author': 'George Orwell'},
    {'id': 2, 'title': 'To Kill a Mockingbird', 'author': 'Harper Lee'}
]
```

## Step 4: Define API Endpoints

### GET All Books
```python
@app.route('/books', methods=['GET'])
def get_books():
    """Retrieve all books"""
    return jsonify({'books': books})
```

Testing:
```bash
curl http://localhost:5000/books
```

### GET Single Book
```python
@app.route('/books/<int:book_id>', methods=['GET'])
def get_book(book_id):
    """Retrieve a specific book by ID"""
    book = next((item for item in books if item['id'] == book_id), None)
    if book is None:
        return jsonify({'message': 'Book not found'}), 404
    return jsonify({'book': book})
```

Testing:
```bash
curl http://localhost:5000/books/1
```

### POST Create New Book
```python
@app.route('/books', methods=['POST'])
def add_book():
    """Create a new book"""
    if not request.json or not 'title' in request.json:
        return jsonify({'message': 'Missing title'}), 400
    
    new_book = {
        'id': max(b['id'] for b in books) + 1 if books else 1,
        'title': request.json['title'],
        'author': request.json.get('author', 'Unknown')
    }
    books.append(new_book)
    return jsonify({'book': new_book}), 201
```

Testing:
```bash
curl -X POST -H "Content-Type: application/json" \
  -d '{"title":"The Great Gatsby","author":"F. Scott Fitzgerald"}' \
  http://localhost:5000/books
```

### PUT Update Book
```python
@app.route('/books/<int:book_id>', methods=['PUT'])
def update_book(book_id):
    """Update an existing book"""
    book = next((item for item in books if item['id'] == book_id), None)
    if book is None:
        return jsonify({'message': 'Book not found'}), 404
    
    book['title'] = request.json.get('title', book['title'])
    book['author'] = request.json.get('author', book['author'])
    return jsonify({'book': book})
```

### DELETE Book
```python
@app.route('/books/<int:book_id>', methods=['DELETE'])
def delete_book(book_id):
    """Delete a book"""
    global books
    books = [book for book in books if book['id'] != book_id]
    return jsonify({'message': 'Book deleted'}), 204
```

## Step 5: Run Your API

```python
if __name__ == '__main__':
    app.run(debug=True, port=5000)
```

Start the server:
```bash
python app.py
```

Output:
```
 * Running on http://127.0.0.1:5000
```

## Step 6: Test Your API

### Using curl (command line)

Get all books:
```bash
curl http://localhost:5000/books
```

Add a new book:
```bash
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{"title":"The Hobbit","author":"J.R.R. Tolkien"}' \
  http://localhost:5000/books
```

Get specific book:
```bash
curl http://localhost:5000/books/1
```

Update a book:
```bash
curl -X PUT \
  -H "Content-Type: application/json" \
  -d '{"title":"1984 Revised"}' \
  http://localhost:5000/books/1
```

Delete a book:
```bash
curl -X DELETE http://localhost:5000/books/1
```

### Using Postman
1. Download [Postman](https://www.postman.com/)
2. Create requests for each endpoint
3. Test different HTTP methods
4. Save requests in collections

## Complete Example Code

```python
from flask import Flask, jsonify, request

app = Flask(__name__)

books = [
    {'id': 1, 'title': '1984', 'author': 'George Orwell'},
    {'id': 2, 'title': 'To Kill a Mockingbird', 'author': 'Harper Lee'}
]

@app.route('/books', methods=['GET'])
def get_books():
    return jsonify({'books': books})

@app.route('/books/<int:book_id>', methods=['GET'])
def get_book(book_id):
    book = next((item for item in books if item['id'] == book_id), None)
    if not book:
        return jsonify({'message': 'Book not found'}), 404
    return jsonify({'book': book})

@app.route('/books', methods=['POST'])
def add_book():
    if not request.json or not 'title' in request.json:
        return jsonify({'message': 'Missing title'}), 400
    
    new_book = {
        'id': max(b['id'] for b in books) + 1 if books else 1,
        'title': request.json['title'],
        'author': request.json.get('author', 'Unknown')
    }
    books.append(new_book)
    return jsonify({'book': new_book}), 201

@app.route('/books/<int:book_id>', methods=['PUT'])
def update_book(book_id):
    book = next((item for item in books if item['id'] == book_id), None)
    if not book:
        return jsonify({'message': 'Book not found'}), 404
    
    book['title'] = request.json.get('title', book['title'])
    book['author'] = request.json.get('author', book['author'])
    return jsonify({'book': book})

@app.route('/books/<int:book_id>', methods=['DELETE'])
def delete_book(book_id):
    global books
    books = [b for b in books if b['id'] != book_id]
    return jsonify({'message': 'Book deleted'}), 204

if __name__ == '__main__':
    app.run(debug=True, port=5000)
```

## Next Steps

- **Add error handling**: Better validation and error messages
- **Add authentication**: Protect endpoints with API keys or OAuth
- **Use a database**: Replace in-memory storage with real database
- **Add logging**: Track API usage and errors
- **Deploy**: Move from local development to production server
- **Add documentation**: Create OpenAPI spec for your API
- **Write tests**: Ensure API reliability
