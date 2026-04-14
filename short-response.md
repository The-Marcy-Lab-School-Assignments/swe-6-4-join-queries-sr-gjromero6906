# Short Response: JOIN Queries and Connecting to Postgres

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

What is the difference between `INNER JOIN` and `LEFT JOIN`? Give a concrete example of when you would use each.

**Your answer:**
An `INNER JOIN` returns only the rows where there is a match in both tables based on the join condition. In contrast, a `LEFT JOIN` returns all rows from the left table and includes matching rows from the right table, or NULL values if no match exists. For example, you would use an `INNER JOIN` to find users who have at least one bookmark. You would use a `LEFT JOIN` when you want to list all users, including those who do not have any bookmarks. This makes `LEFT JOIN` useful for identifying missing relationships in data.

---

## Question 2

Look at this query. What will it return, and why do users with zero bookmarks still appear in the results?

```sql
SELECT users.username, COUNT(bookmarks.bookmark_id) AS total_bookmarks
FROM users
LEFT JOIN bookmarks ON users.user_id = bookmarks.user_id
GROUP BY users.user_id;
```

**Your answer:**
This query returns each user's username along with the total number of bookmarks they have. It uses a `LEFT JOIN`, which ensures that all users are included in the results, even if they do not have any matching rows in the bookmarks table. The `COUNT`(bookmarks.bookmark_id) function counts only non-null bookmark IDs, so users with no bookmarks will have a count of 0. Users with zero bookmarks still appear because the `LEFT JOIN` keeps all rows from the users table. The `GROUP BY` users.user_id groups the results so each user appears only once with their total count.

---

## Question 3

What is the `pg` library and why can't you write SQL directly in a `.js` file without it? And what is a connection pool?

**Your answer:**
The `pg` library is a `Node.js` package used to connect a `JavaScript` application to a `PostgreSQL` database. You cannot write `SQL` directly in a `.js` file and expect it to run because `JavaScript` does not natively understand or execute `SQL` commands. The `pg` library acts as a bridge that sends `SQL` queries from your application to the database and returns the results. A connection pool is a collection of reusable database connections that allows multiple queries to run efficiently without creating a new connection each time. This improves performance and helps manage multiple requests at the same time.

---

## Question 4

What is a parameterized query and what problem does it solve? Rewrite the unsafe query below as a safe parameterized query using `pg`:

```js
// Unsafe — never do this!
pool.query(`SELECT * FROM users WHERE username = '${username}'`);
```

**Your answer:**
A _parameterized query_ is a way of safely inserting user input into a `SQL` query by using placeholders instead of directly embedding values. It helps prevent `SQL` injection attacks by ensuring that user input is treated as data rather than executable `SQL` code. This makes applications more secure when handling dynamic input. The unsafe query directly inserts the username into the string, which can be exploited. A safe version using pg would look like this:

```js
pool.query(`SELECT * FROM users WHERE username = $1`, [username]);
```

This approach separates the SQL logic from the user input, making the query secure and reliable.
