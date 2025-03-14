# UserBorrowBook Query Exercises 📚

## Testing JUnit

For each query created, write a JUnit test using an H2 in-memory database.  
1. Annotate test class with `SpringBootTest` or `@DataJpaTest`  
2. Seed test data in `@BeforeEach` using your repositories or use a `data.sql` with `apliaction.properties`  
3. Verify:  
   - Query returns correct results for matching criteria  
   - Returns empty/null for non-matching inputs  
4. For native queries: Test parameter binding and column aliases  
5. Example structure:  
```java  
@Test  
void findByAuthorAndAvailableTrue_shouldReturnBooks() {  
    bookRepo.save(new Book(...));  
    List result = bookRepo.findByAuthorAndAvailableTrue("Orwell");  
    assertThat(result).hasSize(2).allMatch(b -> b.isAvailable());  
}  
```
Include edge cases (empty results, case sensitivity). Use `@Sql` for complex datasets. Test both derived and native queries.  

**Key focus:** Database state isolation, assertion precision, and query contract validation.


## Key Features Covered 🎯

- Derived query method keywords: `And`, `Or`, `Between`, `Containing`, `GreaterThan`, `IgnoreCase`

- Property traversal: `Book_Author`

- Sorting: `OrderByPublicationDateDesc`

- Native queries with:
  
  - Aggregate functions (`SUM`, `COUNT`)
  - Date functions (`EXTRACT YEAR`)
  - Table joins
  - Complex WHERE clauses

- Parameter binding with `@Param`

- Mixed boolean conditions

- Result projection with `Object[]`

## Book Exercises 📚⇄🧑

### Derived Queries

1. **Easy**: Find all available books by a specific author

```java
List<Book> findByAuthorAndAvailableTrue(String author);
```

2. **Easy**: Find users by exact email match

```java
Optional<UserApp> findByEmail(String email);
```

3. **Medium**: Find books published after a specific date

```java
List<Book> findByPublicationDateAfter(LocalDate date);
```

4. **Medium**: Find users older than a specified age who aren't archived

```java
List<UserApp> findByAgeGreaterThanAndIsArchivedFalse(int age);
```

5. **Medium**: Find books with page count between two values

```java
List<Book> findByPagesQtyBetween(int minPages, int maxPages);
```

6. **Hard**: Find available books by author containing a string (case-insensitive)

```java
List<Book> findByAuthorContainingIgnoreCaseAndAvailableTrue(String authorPart);
```

7. **Hard**: Find users with either first name or last name matching a pattern

```java
List<UserApp> findByUserAppNameContainingOrEmailContaining(String namePart, String emailPart);
```

8. **Expert**: Find books by ISBN or title containing a string, sorted by publication date

```java
List<Book> findByIsbnOrTitleContainingOrderByPublicationDateDesc(String isbn, String titlePart);
```

### **Native Queries**

9. **Medium**: Count books by publication year using native SQL

```java
@Query(value = "SELECT COUNT(*) FROM book WHERE EXTRACT(YEAR FROM publication_date) = :year",         
nativeQuery = true) long countByPublicationYear(@Param("year") int year);
```

10. **Expert**: Find users born between two dates using native SQL

```java
`@Query(value = "SELECT * FROM user_app WHERE dob BETWEEN :start AND :end",         
nativeQuery = true) List<UserApp> findUsersBornBetween(@Param("start") LocalDate start,                                   @Param("end") LocalDate end);
```

## **Borrow Exercises** 📖⇄🧑

### **Derived Queries**

1. **Easy**: Find active borrows for a user (not returned)

```java
List<Borrow> findByUserAndIsReturnedFalse(UserApp user);
```

2. **Easy**: Find borrows by book with return date before specific date

```java
List<Borrow> findByBookAndReturnDateBefore(Book book, LocalDate date);
```

3. **Medium**: Find overdue borrows (return date passed and not returned)

```java
List<Borrow> findByReturnDateBeforeAndIsReturnedFalse(LocalDate currentDate);
```

4. **Medium**: Find borrows with points greater than a value

```java
List<Borrow> findByPointsGreaterThan(int minPoints);
```

5. **Hard**: Find borrows between two dates for a specific user

```java
List<Borrow> findByUserAndBorrowDateBetween(UserApp user,                                            LocalDate start,                                          LocalDate end);
```

6. **Hard**: Find borrows that are either returned or have points above threshold

```java
List<Borrow> findByIsReturnedTrueOrPointsGreaterThan(int pointsThreshold);
```

7. **Expert**: Find borrows by book's author containing a string

```java
List<Borrow> findByBook_AuthorContaining(String authorPart);
```

8. **Expert**: Count borrows by return status for a specific user

```java
long countByUserAndIsReturned(UserApp user, boolean isReturned);
```

### Native Queries

9. **Medium**: Calculate total points for a user using SQL

```java
@Query(value = "SELECT SUM(points) FROM borrow WHERE user_id = :userId",         nativeQuery = true) Integer sumPointsByUser(@Param("userId") String userId);
```

10. **Expert**: Find borrows with associated book and user details (join)

```java
@Query(value = """     SELECT b.*, bk.title, u.user_app_name    FROM borrow b    JOIN book bk ON b.book_id = bk.id    JOIN user_app u ON b.user_id = u.id    WHERE b.return_date < CURRENT_DATE""",       nativeQuery = true) List<Object[]> findOverdueBorrowsWithDetails();
```
